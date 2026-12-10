# acme-rag

A permission-aware hybrid RAG service over enterprise PDFs: the capstone of the
"Vector Search and Production RAG" course. Ask a question as a user; get a short answer
with page citations, built only from documents that user may read. Everything else gets
the same polite "not found", with no hints.

```
PDFs + acl_manifest.csv ──► ingest (PyMuPDF, structure-aware chunks, ACL on every chunk)
                              │  dense vectors (NVIDIA embeddings) + BM25 sparse vectors
                              ▼
                     Qdrant (embedded, data/qdrant/)
                              ▲  ACL filter inside BOTH searches
POST /ask ─► verify token ─► groups from users.yaml ─► dense + BM25 ─► RRF ─► LLM rerank ─► cited answer
```

All the data is synthetic: Acme, its people and every figure are made up.

## Quick start (macOS / Linux)

You need Python 3.11+ (3.12 tested), `make`, and an NVIDIA API key (free at build.nvidia.com).
No Docker, no database server: Qdrant runs embedded in a folder.

```bash
git clone <this repo> acme-rag && cd acme-rag
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # then paste your key into NVIDIA_API_KEY and set JWT_SECRET
make check                      # masked key + one chat and one embedding call
make ingest                     # 7 PDFs -> 56 chunks, about 10 s
make serve                      # http://127.0.0.1:8000  (leave it running)
# in a second terminal:
make ask USER=bob   Q="What was Q3 operating margin?"
make ask USER=alice Q="What was Q3 operating margin?"
```

Open http://127.0.0.1:8000, pick a user, ask. Stop the server (Ctrl+C) before `make eval`
or `make ingest`: embedded Qdrant allows one process at a time.

## Windows (PowerShell)

`make` is optional; every target is one Python command.

```powershell
git clone <this repo> acme-rag; cd acme-rag
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env      # edit .env: NVIDIA_API_KEY, JWT_SECRET
python scripts\check_env.py
python -m app.ingest.pipeline
python -m app.api.main           # leave running
# second PowerShell window (activate the venv again):
python scripts\ask.py bob "What was Q3 operating margin?"
$env:TOKEN = python scripts\dev_token.py bob      # or call the API directly:
Invoke-RestMethod -Method Post http://127.0.0.1:8000/ask -Headers @{Authorization="Bearer $env:TOKEN"} -ContentType application/json -Body '{"question":"What was Q3 operating margin?"}'
python -m pytest
python -m eval.run_eval
```

If `Activate.ps1` is blocked: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Docker (optional)

```bash
cp .env.example .env    # add your key
docker compose up --build        # ingests, then serves on :8000; data/ is mounted
```

## Make targets

| target | what it does |
|---|---|
| `make setup` | create `.venv` and install `requirements.txt` |
| `make check` | load `.env`, print the key masked, ping the chat and embedding models |
| `make corpus` | regenerate the synthetic PDFs (deterministic; they're committed already) |
| `make ingest` | parse, chunk, attach ACLs, embed, upsert; re-running skips unchanged chunks |
| `make inspect CHUNK='q3-report#p3#c1'` | print one chunk's payload |
| `make serve` | FastAPI on http://127.0.0.1:8000 (API + web page) |
| `make token USER=bob` | a dev JWT for a test user |
| `make ask USER=bob Q="..."` | call `POST /ask` as that user and print the JSON |
| `make audit` | the last requests: user, found or not, retrieved and cited chunk IDs |
| `make test` | offline pytest suite (no API key needed) |
| `make eval` | golden set -> scorecard for three retrieval versions -> release gate |
| `make clean` | delete the index, audit log and eval results |

## Users, groups and documents

`users.yaml` is the lab's directory. Groups nest: members of finance, engineering and legal
are also in all-employees.

| user | groups (resolved) | | document | groups (acl_manifest.csv) |
|---|---|---|---|---|
| alice | all-employees | | hr-handbook-2026.pdf (14 pages) | all-employees |
| bob | finance, all-employees | | travel-policy.pdf | all-employees |
| carol | engineering, all-employees | | privacy-summary.pdf | all-employees |
| dave | legal, all-employees | | payments-runbook.pdf | engineering |
| | | | gdpr-erasure-procedure.pdf | legal |
| | | | q3-report.pdf | finance |
| | | | board-minutes.pdf | *not listed: deny by default* |

## How it works

**Ingest** (`app/ingest/`). PyMuPDF reads each page as blocks; bold large text becomes a
heading, `find_tables()` finds tables, which are kept whole as Markdown rows. Chunks are
cut at headings, never cross a page, and start with a breadcrumb
(`Acme HR Handbook 2026 > 13. Parental leave > Parental leave by country`). Each chunk carries
`chunk_id` (`doc#page#n`), page, section path, a SHA-256 content hash, a bounding box, and
its document's `allowed_groups`. A file missing from the manifest gets `[]`: visible to nobody.
Re-ingesting upserts by chunk ID; unchanged hashes are skipped, ACL-only changes update the
payload without re-embedding, and vanished chunks are deleted.

**Index** (`app/index/`). One Qdrant collection, two vectors per chunk:
- `dense`: 2048-d `nvidia/llama-nemotron-embed-vl-1b-v2` embeddings (passage/query input types);
- `bm25`: a sparse vector per chunk. `bm25.py` tokenizes (codes like `E-4012` stay whole),
  and stores BM25's term-frequency part `tf·(k1+1) / (tf + k1·(1 − b + b·len/avg_len))` for each
  token id (CRC32). The collection's sparse vector has `Modifier.IDF`, so Qdrant multiplies in
  IDF at query time. Query vectors are the query's tokens with weight 1. That is BM25, in about
  30 lines, the same scheme FastEmbed's `Bm25` uses.

**Retrieve** (`app/retrieve/`). The user's groups become one filter,
`allowed_groups` matches any of the user's groups, passed **inside** both the dense and the BM25
query, so restricted chunks never reach fusion, the reranker, the prompt or the logs.
Reciprocal rank fusion (k = 60) merges the two lists. The top 20 go to the reranker; anything
scoring under 5/10 is dropped; the best 6 become sources S1..S6.

**Rerank, honestly.** The lecture uses a cross-encoder. No hosted reranker is available on the
NVIDIA account this was built with, and local models aren't downloaded here, so
`rerank.py` asks `openai/gpt-oss-20b` to score all candidates in one call and return JSON.
It's an **LLM relevance scorer**, slower and noisier than a cross-encoder. Replace
`llm_scores()` with any function returning `{chunk_id: score}`.

**Generate** (`app/generate/`). The prompt labels sources S1..S6 with title and page, fences
source text as data, and has three rules: use only the sources, cite every sentence, say
`NOT_FOUND` otherwise. Afterwards `resolve_citations()` keeps only tags that match a retrieved
source (a made-up `[S9]` is dropped) and turns each into title, page and a deep link. No
sources, no valid citations, or `NOT_FOUND` all give the same reply:
"I couldn't find that in documents you have access to."

**API** (`app/api/`). `POST /ask` with `Authorization: Bearer <token>` and `{"question": "..."}`
returns `{answer, citations: [{id, title, page, url}], trace_id}`. The token (HS256, signed
with `JWT_SECRET`) carries only `sub`; groups are resolved on the server from `users.yaml`.
A `groups` field in the body is rejected (422). PDF links and page images are
permission-checked and return the same 404 whether a file is missing or not yours. Every
request is appended to `data/audit.jsonl` (who, question, retrieved and cited chunk IDs).
`/dev/token` exists only when `ACME_DEV_TOKENS=1`, for the web page.

## Tests and eval

`make test` runs offline (in-memory Qdrant, a hashing fake embedder): zero leaks across every
user × probe query × retrieval mode, deny by default, idempotent re-ingest, ACL-only updates
without re-embedding, citation validation, token checks.

`make eval` runs `eval/golden.jsonl` (16 answerable, 3 unanswerable, 7 permission probes)
through dense only, hybrid, and hybrid + rerank, then prints a scorecard: recall@6, MRR,
context precision, citation precision, faithfulness (LLM judge, gpt-oss-20b), answer accuracy,
unanswerable accuracy and leaks. It exits non-zero if any probe leaks or a metric falls under its
gate, so it can gate CI. It takes about 4 minutes (roughly 80 LLM calls).

## Troubleshooting

| symptom | fix |
|---|---|
| `NVIDIA_API_KEY missing` | `cp .env.example .env` and paste the key (no quotes) |
| `HTTP 401/403` from the NVIDIA API | key wrong or expired; regenerate at build.nvidia.com |
| `HTTP 404` for a model | not enabled for your account; set `CHAT_MODEL` / `EMBED_MODEL` in `.env` |
| `Storage folder data/qdrant is already accessed by another instance` | stop `make serve` first |
| `collection has N-d vectors, embedder gives M-d` | you changed `EMBED_MODEL`: `make clean && make ingest` |
| `cannot reach http://127.0.0.1:8000` | start `make serve` in another terminal |
| `JWT_SECRET is missing or shorter than 32 characters` | set a long random `JWT_SECRET` in `.env` |
| port 8000 busy | `PORT=8001 make serve` and `ACME_URL=http://127.0.0.1:8001 make ask ...` |
| Windows: `make` not found | use the PowerShell commands above |
| SSL errors behind a corporate proxy | point `SSL_CERT_FILE` at your proxy's CA bundle |

## Layout

```
acme-rag/
├── Makefile · requirements.txt · .env.example · docker-compose.yml · Dockerfile
├── users.yaml                  # test users and nested groups
├── data/
│   ├── pdfs/                   # the synthetic Acme PDFs (scripts/make_corpus.py)
│   └── acl_manifest.csv        # path -> groups; unlisted = deny by default
├── app/
│   ├── ingest/  parse.py chunk.py acl.py pipeline.py     # step 1
│   ├── index/   store.py bm25.py                         # Qdrant: dense + BM25 + filters
│   ├── retrieve/ search.py rrf.py rerank.py              # step 2
│   ├── generate/ prompt.py citations.py answer.py        # step 3
│   ├── api/     main.py auth.py static/                  # POST /ask, web page
│   ├── service.py  nvidia.py  config.py  models.py
├── eval/  golden.jsonl  run_eval.py                      # step 5
├── scripts/ make_corpus.py check_env.py dev_token.py ask.py inspect_chunk.py
└── tests/ test_permissions.py test_ingest.py test_citations.py test_auth.py
```
