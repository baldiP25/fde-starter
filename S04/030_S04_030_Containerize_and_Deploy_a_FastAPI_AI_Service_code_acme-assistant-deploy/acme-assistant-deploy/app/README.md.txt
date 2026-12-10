# acme-assistant-api

Acme's internal AI assistant as a service: a FastAPI application built step by step in
Section 3 (Modern API & Backend Engineering) of the Generative AI FDE Program, with a fast,
offline test suite. Acme Corp, its people and its documents are fictional.

- REST under `/v1` and `/v2`: health checks, documents CRUD, `POST /v1/ask` (deprecated) and `POST /v2/ask`
- GraphQL at `/graphql` for dashboards (GraphiQL in the browser in dev)
- answers from `openai/gpt-oss-20b` on the NVIDIA API, grounded in Section 2's records
  (`fixtures/records.sample.jsonl`) with a small keyword retriever (real retrieval: Section 8)
- 64 tests that run in about two seconds with no key and no network, plus one opt-in live test

`X-Acme-User` (lena, priya, bob, alice) is a **dev stub, not security**: anyone can send that header.
Section 14 replaces it with real token validation. Section 4 puts this service in a container.

## Checkpoints (one git tag per lecture)

| Tag | Video | What it adds |
|---|---|---|
| `s03-v1` | 1 · FastAPI & REST | `/healthz`, `/readyz`, documents from the fixture, `POST /v1/ask` with a timeout (504), SSE preview |
| `s03-v2` | 2 · Pydantic | `app/models/`: `extra="forbid"`, length limits, separate create/update/output models; `scripts/smoke.sh` → three 422s |
| `s03-v3` | 3 · DI, middleware, CORS | `app/deps.py`, `app/llm.py` (`LLMClient`, `NvidiaLLMClient`, `FakeLLMClient`), request-ID/timing/JSON-log middleware, CORS from `CORS_ORIGINS`, `lifespan` |
| `s03-v4` | 4 · CRUD & errors | SQLAlchemy + SQLite, Alembic, `app/repositories/`, unique `sha256` (409), keyset pagination, `ETag`/`If-Match` (412/428), `Idempotency-Key`, soft delete, RFC 9457 Problem Details; smoke → 201 → 409 → 201 (replayed) → 412 |
| `s03-v5` | 5 · GraphQL | Strawberry schema at `/graphql`: `documents`, `document`, `tagDocument`, DataLoaders, depth limit 5 |
| `s03-v6` | 6 · Versioning | `/v2/ask` with `pages` and `usage`, adapters, `Deprecation`/`Sunset` on `/v1/ask`, committed `openapi.v1.json` + contract test |
| `s03-final` | 7 · Hands-on testing | the test suite, `make test / test-live / cov / lint`, `tasks.ps1`, `docs/coverage.txt` |

`git checkout s03-v4` (for example) takes you to the end of that lecture.

## Quick start

You need Python 3.12 and git. An NVIDIA API key (build.nvidia.com) is needed only to run the
service against the real model and for `make test-live`; the test suite needs none.

**macOS / Linux**

```bash
git clone <this repo> acme-assistant-api && cd acme-assistant-api
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
make test                       # 64 passed, offline
cp .env.example .env            # then paste your NVIDIA_API_KEY into .env
make serve                      # migrations + seed, then http://localhost:8000/docs
```

Port 8000 taken (`address already in use`)? `make serve PORT=8080`.

**Windows (PowerShell)**

```powershell
git clone <this repo> acme-assistant-api; cd acme-assistant-api
py -3.12 -m venv .venv; .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m pytest -q             # or .\tasks.ps1 test
Copy-Item .env.example .env     # then paste your NVIDIA_API_KEY into .env
.\tasks.ps1 serve               # or: .\tasks.ps1 serve -Port 8080
```

`tasks.ps1` has the same targets as the Makefile (setup, db, dev, serve, test, test-live, cov, lint,
clean). `scripts/smoke.sh` is bash: on Windows run it from Git Bash or WSL. In WSL2 the Linux steps work as-is.

**Ask a question** (second terminal, server running):

```bash
curl -s localhost:8000/v2/ask -H 'Content-Type: application/json' -H 'X-Acme-User: lena' \
  -d '{"question": "How many weeks of parental leave do I get in Germany?"}'
```

PowerShell: `Invoke-RestMethod localhost:8000/v2/ask -Method Post -ContentType application/json -Headers @{"X-Acme-User"="lena"} -Body '{"question": "How many weeks of parental leave do I get in Germany?"}'`

## The tests

```text
tests/
  conftest.py            fixtures: settings, engine, db, fake_llm, app (dependency_overrides), client, as_user
  test_models.py         unit: Pydantic contracts (parametrized bad inputs), catalog, retriever
  test_documents_api.py  API: 201 + Location, 404/409/412/422/428 Problem Details, Idempotency-Key, cursors
  test_ask_api.py        API: citations, what the fake LLM was shown, 504/503/500, 403, v1 vs v2, SSE
  test_llm_client.py     the real NvidiaLLMClient over a mock HTTP transport: body, timeout, 429 retry
  test_graphql.py        Bob's query, SQL count constant as documents grow, depth limit, tagDocument
  test_middleware.py     request IDs, Server-Timing, JSON access log, CORS, settings from env
  test_migrations.py     Alembic builds exactly the schema the models describe
  test_contract.py       the /v1 OpenAPI contract equals the committed openapi.v1.json
  test_live.py           ONE real NVIDIA call, marked @pytest.mark.live, skipped by default
```

| Command | What it does |
|---|---|
| `make test` | `pytest -q`: everything except `live`; no key, no network |
| `pytest -q --durations=5` | the five slowest tests |
| `make test-live` | `pytest -m live -s`: one real call; asserts the schema and the citation, not the wording |
| `make cov` | coverage of `app/` (files with gaps on screen; full table in `docs/coverage.txt`) |
| `make lint` | `ruff check` |
| `python scripts/show_prompt.py "<question>" --user alice` | the exact prompt the LLM would see (FakeLLMClient, no call) |

Notes:
- **Fakes vs mocks.** `FakeLLMClient` is a working stand-in you inspect afterwards (`fake_llm.calls[0]`
  is the prompt). The `NvidiaLLMClient` tests keep the real SDK and fake only the wire.
- **Why not respx?** respx patches `httpx`, but `openai` 3.x sends requests through `httpx2`, so respx
  never sees them (we checked: the request went to the real network). `httpx2.MockTransport` works.
- **Overrides are per app.** `conftest.py` builds a fresh app per test and clears
  `app.dependency_overrides` afterwards, so nothing leaks between tests.
- **Windows.** `tmp_path` uses `pathlib`, so paths just work. SQLite locks open files on Windows:
  each test gets its own file and the `engine` fixture disposes it before `tmp_path` is cleaned up.

## Exercise: a 422 that doesn't echo the question

FastAPI's default 422 sends every invalid input back to the client: a 2 MB question gets a 2 MB error.
Write the test first, watch it fail, then fix it. Add to `tests/test_ask_api.py`:

```python
def test_a_422_does_not_echo_the_question(client, as_user):
    question = "x" * 2001
    r = client.post("/v1/ask", json={"question": question}, headers=as_user("lena"))
    assert r.status_code == 422
    assert r.json()["detail"][0]["type"] == "string_too_long"
    size = len(r.content)
    assert size < 1000, f"the 422 is {size} bytes: it echoes the question back"
```

<details><summary>One fix (in <code>app/errors.py</code>, inside <code>install()</code>)</summary>

```python
from fastapi.exceptions import RequestValidationError   # at the top

    @app.exception_handler(RequestValidationError)  # the default 422 echoes every bad input back
    async def on_invalid(request: Request, exc: RequestValidationError) -> JSONResponse:
        errors = [{"type": e["type"], "loc": e["loc"], "msg": e["msg"]} for e in exc.errors()]
        return JSONResponse({"detail": errors}, status_code=422,
                            headers={"X-Request-ID": request.state.request_id})
```
Same documented shape (`detail[].loc/msg/type`), so the `/v1` contract test still passes.
</details>

## Configuration (`.env`)

| Variable | Default | |
|---|---|---|
| `NVIDIA_API_KEY` | — | never commit it; `.env` is in `.gitignore` |
| `NVIDIA_BASE_URL` | `https://integrate.api.nvidia.com/v1` | OpenAI-compatible endpoint |
| `LLM_MODEL` | `openai/gpt-oss-20b` | |
| `LLM_TIMEOUT` | `30` | seconds; a timeout becomes a 504 |
| `CORS_ORIGINS` | `https://intranet.acme.example` | comma-separated exact origins |
| `DATABASE_URL` | `sqlite:///./acme.db` | Postgres in Section 4 |
| `APP_ENV` | `dev` | GraphiQL only in `dev` |

## Layout

```text
app/main.py            create_app(): lifespan (one LLM client, the engine), errors, routers, CORS, middleware
app/api/v1/            health, documents, ask (deprecated), finance;  app/api/v2/ask.py
app/api/adapters.py    to_v1() / to_v2();  app/api/deprecation.py  Deprecation/Sunset/Link headers
app/graphql/schema.py  Strawberry schema, DataLoaders, depth limit
app/services/ask.py    one ask implementation behind both versions
app/models/            Pydantic contracts (v1 frozen, v2 next to it)
app/repositories/      SQL lives here; handlers stay thin
app/db.py app/errors.py app/deps.py app/llm.py app/middleware.py app/config.py app/catalog.py app/retrieval.py app/seed.py
migrations/            Alembic;  openapi.v1.json  the committed /v1 contract;  .github/workflows/ci.yml  reference only
```
