# embedder

Shared text embeddings over HTTP, built on
[fastembed](https://github.com/qdrant/fastembed) (ONNX Runtime, no torch). One
process keeps the model in memory and serves vectors to several projects, so
none of them loads its own copy.

```bash
curl -s http://127.0.0.1:9110/v1/embed \
  -H 'Authorization: Bearer <token>' -H 'Content-Type: application/json' \
  -d '{"input": ["почему не открывается кабинет клиента"], "type": "query"}'
# {"model": "sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2", "dim": 384, "data": [[...]]}
```

## Architecture

```mermaid
flowchart LR
    subgraph projects["Client projects"]
        indexer["Indexer<br/>type: document"]
        search["Search<br/>type: query"]
    end

    subgraph host["Host, mesh address :9110"]
        api["embedder<br/>FastAPI under pm2"]
        model["fastembed model<br/>ONNX Runtime"]
    end

    vdb[("Vector DB<br/>collection per project")]

    indexer -- "POST /v1/embed" --> api
    search -- "POST /v1/embed" --> api
    api -- "model prefix added,<br/>one request at a time" --> model
    projects -. "store and search vectors" .-> vdb
```

| Decision | Effect |
|---|---|
| fastembed on ONNX Runtime instead of torch | ~0.5 GB of RAM with the default model, ~10 ms per one-string request on CPU |
| One uvicorn worker, requests handled one at a time | one copy of the model in memory; ONNX Runtime takes `EMBEDDER_THREADS` cores and leaves the rest of the shared host alone |
| The client sends `type`, the service adds the model's prefix | switching to a model trained with prefixes (e5, nomic) needs no client changes |
| Vectors are normalised to unit length | cosine and dot product give the same order |
| Listens on the WireGuard mesh address, not `0.0.0.0` | not reachable from the internet |

## API

| Method | Body | Response |
|---|---|---|
| `POST /v1/embed` | `{"input": [strings], "type": "query" \| "document"}` | `{"model", "dim", "data": [[float]]}` |
| `GET /health` | | `{"status": "ok", "model", "dim"}`, no token needed |

`type` says what is being encoded: a question (`query`) or a piece of the
corpus (`document`, the default).

| Check | Limit | Status |
|---|---|---|
| Token in `Authorization: Bearer` | must match `EMBEDDER_TOKEN` | 401 |
| Strings per request | 64 | 413 |
| Characters per string | 500 | 413 |
| Empty or blank string | | 422 |

The service checks characters, the model counts tokens, and the two limits
differ:

- over 500 characters: the service returns 413;
- over 128 tokens: the model silently drops the rest, even under 500 characters.

How much Russian text fits in 128 tokens:

| Russian text | Fits in 128 tokens |
|---|---|
| prose | ~550 characters |
| technical, with Latin words | ~490 characters |
| digits and addresses | ~340 characters |

On the client side:

- cut long documents into chunks of ~350-400 characters;
- compare `model` and `dim` from the response with the ones the collection was
  indexed with, because vectors from different models can't be compared.

## Models

Default: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`, which
handles Russian well.

| Metric | Default model |
|---|---|
| Dimensions | 384 |
| Weights | ~240 MB |
| RAM, always held | ~0.5 GB |
| RAM, usual peak | ~0.9 GB |
| One-string request | ~10 ms on CPU |
| 200 long chunks | ~13 s |

Models trained with prefixes get them from the service:

| Model | `query` | `document` |
|---|---|---|
| `intfloat/multilingual-e5-large` | `query: ` | `passage: ` |
| `nomic-ai/nomic-embed-text-v1`, `-v1.5`, `-v1.5-q` | `search_query: ` | `search_document: ` |

Other models run without prefixes. If fastembed describes a model as needing
prefixes and it is missing from `PREFIXES` in `embedder/model.py`, the service
logs a warning at startup.

## Configuration

`EMBEDDER_*` variables in `.env` (see `.env.example`):

| Variable | Default | What it does |
|---|---|---|
| `EMBEDDER_HOST` | `127.0.0.1` | bind address; on the server, the mesh IP |
| `EMBEDDER_PORT` | `9110` | port |
| `EMBEDDER_TOKEN` | empty | Bearer token; empty turns auth off (local development only) |
| `EMBEDDER_MODEL` | `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2` | fastembed model; a new model means reindexing every client collection |
| `EMBEDDER_CACHE_DIR` | `models` | weights directory inside the app, survives restarts |
| `EMBEDDER_THREADS` | `2` | ONNX Runtime threads |
| `EMBEDDER_MAX_INPUTS` | `64` | strings per request |
| `EMBEDDER_MAX_CHARS` | `500` | characters per string |
| `EMBEDDER_MAX_MEMORY` | `1500M` | pm2 restarts the process above this; `multilingual-e5-large` needs ~4G |

`EMBEDDER_HOST`, `EMBEDDER_PORT` and `EMBEDDER_MAX_MEMORY` are read by
`ecosystem.config.js` (pm2), the rest by the service.

## Quick start

```bash
python -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env
.venv/bin/python -m embedder.model      # download weights into ./models (2-3 min the first time)
pm2 start ecosystem.config.js           # or: .venv/bin/uvicorn embedder.app:app --port 9110
```

Tests run against a fake model, without downloading weights:

```bash
.venv/bin/pip install -r requirements-dev.txt && .venv/bin/python -m pytest
```

## What lives where

| Repository | Contents |
|---|---|
| this one | service code, pm2 config, tests |
| [`gistrec-cloud/infra`](https://github.com/gistrec-cloud/infra) | host, pm2 app deployment, firewall, availability probe and alert |

| Path | Contents |
|---|---|
| `embedder/app.py` | HTTP API: token, limits, one request at a time |
| `embedder/model.py` | model loading, prefixes, normalisation; `python -m embedder.model` downloads weights |
| `embedder/config.py` | `EMBEDDER_*` settings |
| `ecosystem.config.js` | pm2: address, port and memory limit from `.env` |
| `tests/` | API tests on a fake model |

## License

MIT
