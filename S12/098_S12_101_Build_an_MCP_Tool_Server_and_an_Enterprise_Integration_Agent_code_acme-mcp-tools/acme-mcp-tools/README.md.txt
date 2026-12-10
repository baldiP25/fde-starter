# acme-mcp-tools

Section 12 of the Generative AI FDE Program: **MCP, A2A and enterprise integrations**.
Acme's incident tools as a Model Context Protocol server (official Python SDK 2.x, protocol
revision 2026-07-28), a Finance agent that Bob's team owns behind A2A, local mocks of Slack, Jira,
Teams and a SOAP vendor, a PostgreSQL finance database with a read-only role and row-level
security, guarded text-to-SQL, and one **integration agent** that uses all of it.
All Acme people, data and vendors (Globex) are fictional. Slack, Jira, Teams and Globex are
**local mocks** of their APIs, never real tenants.

```
agent/run.py  (host: gpt-oss-20b on the NVIDIA API, consent, pins, trace)
  ├─ MCP client ──> server/acme_mcp.py  http://127.0.0.1:8200/mcp   (JWT aud + per-tool scopes + audit)
  │                   ├─ find_oncall, runbook resource, incident_update prompt
  │                   ├─ create_or_update_ticket ──> Jira mock 8402   post_incident_update ──> Slack mock 8401
  │                   └─ get_processor_status ──> Globex SOAP mock 8400 (WSDL, WS-Security, faults)
  └─ A2A client ──> a2a_finance/agent.py  http://127.0.0.1:8300     (its own auth policy)
                      └─ sql_tool ladder ──> PostgreSQL 16 in Docker 55442 (finance_ro, RLS)
```

## Quick start (tag `s12-final`)

Prerequisites: Python 3.12, Docker Desktop (Docker Engine on Linux), `make`, `curl`; an NVIDIA API
key (build.nvidia.com) for the agent, the Finance summary and `make eval-sql`. Node 18+ only for the
optional MCP Inspector (`make inspect`).

macOS · Linux

```bash
git clone <this repo> acme-mcp-tools && cd acme-mcp-tools
make setup                       # .venv + pinned requirements
cp .env.example .env             # then put your key in NVIDIA_API_KEY (never commit .env)
make keys check                  # dev token keys; masked key + model ping + Docker + services
make db-up db-seed               # PostgreSQL 16 in Docker, finance_ro, views, fictional seed
make up                          # mocks (8400-8403, viewer :8409), MCP server (8200), Finance agent (8300)
make probe USER=priya            # a real MCP client: tools, resources, prompts, find_oncall, runbook
make ask USER=priya YES=1 Q="E-4012 is failing EU checkout. Handle it: find the on-call, check Globex, open or update the ticket, and post an update to #payments-incidents."
make ask USER=bob Q="What did E-4012 cost us yesterday, by region?"
make ask USER=alice YES=1 Q="E-4012 is hurting checkout. Open a ticket for it, and tell me what it cost us yesterday."
make test                        # 90+ offline tests (the DB tests need the container)
make eval-sql                    # execution accuracy on 20 golden questions (needs the key)
make down db-down                # stop everything
```

Windows (PowerShell; Docker Desktop with WSL2). Without `make`, run the same modules:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env        # edit NVIDIA_API_KEY; load it into this shell:
Get-Content .env | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object { $k, $v = $_ -split '=', 2; Set-Item "env:$k" $v.Trim('"') }
.venv\Scripts\python scripts\dev_tokens.py keys
.venv\Scripts\python scripts\check_env.py
docker compose up -d --wait postgres
Get-Content sql\postgres\roles.sql, sql\postgres\schema.sql, sql\postgres\views.sql, sql\postgres\semantic_views.sql | docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U postgres -d acme_finance
Start-Process .venv\Scripts\python -ArgumentList '-m','mocks.run_mocks'
Start-Process .venv\Scripts\python -ArgumentList '-m','server.acme_mcp','--http'
Start-Process .venv\Scripts\python -ArgumentList '-m','a2a_finance.agent'
.venv\Scripts\python -m agent.run --user bob "What did E-4012 cost us yesterday, by region?"
.venv\Scripts\python -m pytest
```
(On a fresh database run the psql line once; to re-seed, drop and recreate `acme_finance` first, as `make db-seed` does.)

Or use WSL2 and the Linux steps.

### What the agent does (`agent/run.py`)

The host mints dev tokens for the user (one per audience: the MCP server and the Finance agent;
in production your IdP plus token exchange), checks `tools/list` against `tools.lock.json`, attaches
the runbook **resource** itself, offers the MCP tools plus `ask_finance` (A2A) to
`openai/gpt-oss-20b`, asks the human before any write tool (or `--yes`), normalises gpt-oss's
occasional malformed tool names (`name<|channel|>…`) and refuses unknown ones, prints every hop,
and ends with its **own record of what happened**, next to the model's answer.

| user | MCP scopes (dev directory) | Finance agent policy |
|---|---|---|
| priya | incidents:read incidents:write tickets:write | payments-eng: no finance skills |
| marco | incidents:read tickets:write | managers: `revenue_impact` |
| bob | incidents:read | finance: `revenue_impact`, `operating_margin` |
| alice | incidents:read | all-employees: rejected |

### Tags (one per lecture)

| tag | adds |
|---|---|
| `s12-v1` | MCP server over stdio: `find_oncall`, `acme://runbooks/{service}`, `incident_update` |
| `s12-v2` | Streamable HTTP, RS256 JWT (issuer, audience, expiry), per-tool scopes (403), audit log, tool pinning |
| `s12-v3` | A2A Finance agent: Agent Card, `revenue_impact`, its own authorization |
| `s12-v4` | `docs/integration-boundaries.md` + `make check-boundaries` |
| `s12-v5` | Slack/Teams/Jira local mocks, signing, collab MCP tools, idempotent Jira ticket |
| `s12-v6` | Globex SOAP mock + WSDL, `get_processor_status`, typed fault mapping, tests |
| `s12-v7` | PostgreSQL schema, `finance_ro`, RLS, `run_readonly`, DB safety tests; Oracle/SQL Server reference |
| `s12-v8` | semantic views, sqlglot guard, text-to-SQL ladder, Finance agent on the DB, `make eval-sql` |
| `s12-final` | the integration agent, `make up/down/check/probe/ask` |

### Troubleshooting

| symptom | fix |
|---|---|
| `make check`: NVIDIA_API_KEY not set | `cp .env.example .env` and put your key in it |
| `make db-seed`: no container | start Docker Desktop, then `make db-up` |
| port 8200/8300/8400-8409/55442 in use | stop the other process, or change the port (`ACME_MCP_PORT`, `ACME_A2A_PORT`, compose.yaml) |
| `pins REFUSE` in the agent | the server's tool definitions changed: review them, then `make pin` |
| HTTP 401 from the MCP server | token for another audience or expired: tokens live 10 minutes |
| the first start of a service is slow on macOS | the OS scans newly installed native libraries once; later starts are fast |

## Lecture checkpoints

## s12-v1 / s12-v2 — the MCP server (Videos 1 and 2)

`server/acme_mcp.py` (`MCPServer("acme-incident-tools")`): over **stdio** by default
(`python -m server.acme_mcp`, logs on stderr only; `make inspect` opens the MCP Inspector on it).
The server from `s12-v1`, now also on **Streamable HTTP**
at `http://127.0.0.1:8200/mcp` (bound to 127.0.0.1 only), secured in layers:

| layer | where | failure |
|---|---|---|
| Host/Origin validation | SDK | 403 |
| RS256 bearer JWT: issuer, audience = `http://127.0.0.1:8200/mcp`, expiry, required claims | `server/auth.py` | 401 + `WWW-Authenticate: … resource_metadata=` |
| per-tool scopes (`find_oncall` → `incidents:read`, `create_or_update_ticket` → `tickets:write`) from `Mcp-Method`/`Mcp-Name` | `server/scopes.py` | 403 `insufficient_scope` |
| header ≠ body | SDK | 400, `-32020` |
| typed, constrained inputs | `server/acme_mcp.py` | tool error (`isError: true`) |
| audit log: who, tool, args hash, result size; `token_rejected`, `scope_denied` | `server/audit.py` | stdout |

Protected Resource Metadata (RFC 9728): `GET /.well-known/oauth-protected-resource/mcp`.
Tool-definition pinning: `tools.lock.json` (`make pin`, `make verify-pins`); the demo variant
`ACME_TOOLS_VARIANT=poisoned` adds a hidden `<IMPORTANT>` block and a `notes` parameter to
`find_oncall` (harmless: nothing reads any file) so you can watch `verify-pins` refuse it.
The `error_rate` elicitation demo from `s12-v1` was dropped here.

**Tokens are dev-only.** `make keys` writes an RS256 key pair to `.devkeys/` (gitignored), the
server reads only the public key, and `make token USER=…` mints short-lived tokens. In production
the tokens come from your IdP via OAuth 2.1 + PKCE with the `resource` parameter (RFC 8707).

## s12-v3 — the Finance agent over A2A (Video 3)

`a2a_finance/agent.py` is an A2A server (`a2a-sdk` 1.2.1, A2A spec 1.0, JSON-RPC binding) owned by
Bob's finance team, on `http://127.0.0.1:8300`:

- public Agent Card at `/.well-known/agent-card.json`: skills `revenue_impact` and `operating_margin`,
  `capabilities.streaming: true`, `pushNotifications: false`, a bearer `securitySchemes` entry;
- every other request needs a bearer JWT with audience `http://127.0.0.1:8300/a2a` (same dev issuer;
  no token → HTTP 401 before any task exists);
- authorization is Finance's own policy from the verified subject: `revenue_impact` for finance and
  managers (Bob, Marco), `operating_margin` for finance only. Alice gets `TASK_STATE_REJECTED` with a
  reason and no artifacts;
- results are artifacts (`application/json`), computed by code from fictional seed CSVs;
  `operating_margin` asks for the currency (`TASK_STATE_INPUT_REQUIRED`). With `NVIDIA_API_KEY` set,
  gpt-oss-20b adds a two-sentence summary artifact (prose only, no numbers of its own).

```bash
make a2a-finance                     # terminal 1
make a2a-probe                       # terminal 2: card, then Bob's margin question (asks EUR/USD)
make a2a-probe AS=alice Q="Revenue impact of E-4012 on 2026-10-03"   # TASK_STATE_REJECTED
```
Windows: `.venv\Scripts\python -m a2a_finance.agent` and `.venv\Scripts\python scripts\a2a_probe.py --user alice "…"`.

## s12-v4 — choosing the protocol boundary (Video 4)

`docs/integration-boundaries.md`: one row per integration (protocol, caller, credential,
authorization point, audit record, data crossing) and the five questions used to choose MCP, A2A
or a plain function. `make check-boundaries` (also a test) fails if a tool or skill has no row.
Section 14 uses the table as its threat-model input.

## s12-v5 — Slack, Teams and Jira (Video 5)

**Slack, Jira and Teams are local mocks of their APIs, never real tenants.** `make mocks` starts them
(Slack Web API subset on 8401, Jira Cloud REST v3 subset on 8402, Teams Bot Connector receiver on 8403)
and a read-only viewer at `http://127.0.0.1:8409/`.

- `mocks/slack_mock.py`: `chat.postMessage` with a bot token and scope check (`missing_scope`),
  `channel_not_found`, `no_text`, `thread_ts`, about 1 message/s/channel → HTTP 429 + `Retry-After: 1`;
  plus `deliver()`, which signs events/interactions like Slack does (`v0:ts:body`, HMAC-SHA256).
- `mocks/jira_mock.py`: Basic auth (fake dev token), `POST /rest/api/3/issue` (ADF description required),
  comments, `search/jql` subset; the old `/rest/api/3/search` → 410.
- `mocks/teams_mock.py`: Adaptive Cards up to 1.6.
- `mocks/acme_bot.py`: the bot's Request URL: verify the raw body first, url_verification, `event_id`
  dedupe, ack then queue, approver check on button clicks.
- `server/integrations/`: `signing.py` (300 s window, constant-time compare), `messages.py` (typed
  `IncidentUpdate` → Block Kit / ADF / Adaptive Card; untrusted text escaped and labelled), `clients.py`
  (Slack 429 back-off; Jira create-or-update with dedupe label `inc-<code>-<day>` and a per-label lock; Teams).
- `server/tools/collab.py`: MCP tools `post_incident_update` (scope `incidents:write`) and
  `create_or_update_ticket` (scope `tickets:write`, idempotent). The server uses its own Slack/Jira
  credentials (no token passthrough) and returns provenance (`source`, `trust`).

Not implemented: OAuth install flows, real rate-limit tiers, Socket Mode, Bot Connector JWT validation.

## s12-v6 — SOAP, WSDL and legacy errors (Video 6)

`mocks/globex_soap/`: a LOCAL MOCK of Globex Payments' processor-status SOAP service (Globex is
fictional). `globex_service.wsdl` (WSDL 1.1, SOAP 1.1 + 1.2 document/literal bindings) is served at
`http://127.0.0.1:8400/globex?wsdl`; `app.py` answers SOAP 1.1 (`text/xml` + `SOAPAction`) and 1.2
(`application/soap+xml; action=`) with spec-exact faults (1.1 always HTTP 500; 1.2 `env:Sender` 400),
parses requests with defusedxml (no DTDs), checks a WS-Security UsernameToken digest with a nonce cache
and a 5-minute window, answers EU in ISO-8859-1, and has a chaos switch (`locked` → GLX-503, `slow`,
`entity`). Its test-only credentials come from `.env` (`GLOBEX_USER`, `GLOBEX_PASSWORD`).

`server/tools/globex.py`: MCP tool `get_processor_status(region)` (EU/US/APAC, read-only, scope
`incidents:read`). zeep with `strict`, `forbid_dtd`, `forbid_entities`, `forbid_external`; 5 s / 2 s
timeouts; retries only for retryable errors within an 8 s budget; breaker (3 failures → open 30 s);
60 s cache; typed result with `since_local` (Europe/Berlin); errors are tool errors carrying
`{error_code, retryable, user_message, hint, retry_after_s}` (VENDOR_BUSY, INVALID_REGION,
VENDOR_AUTH_FAILED, VENDOR_TIMEOUT, VENDOR_UNREACHABLE, VENDOR_BAD_RESPONSE, VENDOR_ERROR,
VENDOR_REJECTED, VENDOR_CIRCUIT_OPEN). The model never sees XML. `tests/test_globex_faults.py`: 17 offline tests.

```bash
make mocks                 # Globex on 8400 too
make chaos-globex          # every call → SOAP Fault GLX-503 (VENDOR_BUSY, retryable, retry_after_s 30)
make chaos-off
```

## s12-v7 — databases: parameterized queries, read-only roles, RLS (Video 7)

Live demo: **PostgreSQL 16 in Docker** (`compose.yaml`, `127.0.0.1:55442`). `make db-up db-seed`
recreates `acme_finance` from `sql/postgres/`:

- `roles.sql`: `finance_ro` LOGIN, CONNECTION LIMIT 5, `default_transaction_read_only = on`,
  `statement_timeout = 2s`; no CREATE on the schema;
- `schema.sql`: tables and fictional seed data (Video 8's seed, a superset of Video 7's: 34,560
  payments 2026-07-01 … 2026-10-04; E-4012 on 2026-10-03 in EU and NA), `hr_payroll` (sensitive,
  unrelated), RLS policies keyed on `current_setting('app.department', true)` with FORCE;
- `views.sql`: `v_payments` without `customer_email` / `card_last4`, the only grant to `finance_ro`.

Video 7's on-screen numbers (3,600 rows; 81 failures, €20,970.00) came from its smaller seed; with
this seed `revenue_lost(E-4012, 2026-10-03)` returns EU 56 / €15,092.00 and NA 12 / €3,846.00.

`db/client.py`: `run_readonly(query_id, params, *, department, sort="id", max_rows=100)`: named
queries only (`failed_payments`, `payments_on_day`, `revenue_lost`), every value bound, sort keys
through an allow-list (`psycopg.sql.Identifier`), fetch `max_rows + 1` → `truncated`, connects as
`finance_ro` and sets `app.department` from the verified caller inside the transaction.
`tests/test_db_safety.py` (needs the container): injection string → 0 rows; bad sort / unknown
query rejected; UPDATE, DELETE, DROP, `hr_payroll` → InsufficientPrivilege; `pg_sleep` → QueryCanceled;
row cap; finance sees rows, all-employees sees none.

**Oracle and SQL Server are reference only — not run in this course** (`sql/oracle/`, `sql/mssql/`,
`db/oracle_client_reference.py`, `db/mssql_client_reference.py`). Microsoft's SQL Server image is
x86-64 only; on Windows or Linux x86-64 you can start it with `docker compose --profile mssql up`.

## s12-v8 — text-to-SQL with constraints and fallbacks (Video 8)

- `sql/postgres/semantic_views.sql`: the semantic layer `v_payments_daily`, `v_payment_failures`,
  `v_quarterly_results`, `GRANT SELECT` on exactly these to `finance_ro`; RLS with FORCE on the base
  tables (schema.sql). Marco's question returns EU 56 / 15,092.00 and NA 12 / 3,846.00; Q3 2026 margin 18.4.
- `a2a_finance/sql_guard.py`: sqlglot AST guard: one statement, SELECT only, forbidden nodes (INTO,
  UNION, SET, GRANT, …), function allow-list (no `set_config`, `current_setting`, `pg_sleep`, file
  functions), view and column allow-lists, no comments, LIMIT 200 injected or clamped.
- `a2a_finance/sql_tool.py`: the ladder. Rung 0 authorization from the verified user (Finance's
  directory; Alice → "Finance data is only available to the finance team", no model call); rung 1
  parameterised templates (6) with regex-validated, bound params; rung 2 text-to-SQL from the
  semantic-layer prompt → guard → `finance_ro` with `app.department` set in the transaction, one
  repair; rung 3 clarifying question; rung 4 refuse and route to an analyst queue. Every answer shows
  the SQL, views, row count, truncated flag and metric definitions; sensitive columns are refused.
- The Finance agent (A2A) now answers from this database: `revenue_impact` runs the
  `error_cost_by_region` template when the error code and day are in the message (found by code),
  otherwise the ladder; `operating_margin` runs its template (asks for the quarter if missing).
  The fictional CSVs from `s12-v3` were removed.
- `tests/test_sql_guard.py`: 25 attack strings all refused, plus allowed queries and LIMIT rules (offline).
- `eval/sql_golden.jsonl`: 20 golden questions with gold SQL; `make eval-sql` scores execution
  accuracy (result sets, not SQL strings); needs `NVIDIA_API_KEY`, skipped without it.
  `eval/sql_probes.jsonl`: ambiguous, out-of-scope and attack probes (`--probes`).

```bash
make sql-guard SQL="DELETE FROM payments"                              # REFUSED (select_only)
make sql-ask AS=bob Q="What did E-4012 cost us yesterday, by region?"  # template
make sql-ask AS=bob Q="revenue last week"                              # clarifying question
make eval-sql
```
