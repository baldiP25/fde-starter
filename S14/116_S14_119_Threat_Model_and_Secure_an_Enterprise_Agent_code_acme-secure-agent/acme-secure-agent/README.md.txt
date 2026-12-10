# acme-secure-agent

The Section 14 repo of the **Generative AI FDE Program**: Acme's internal assistant (the Section 12
integration agent) made production-safe, one control per lecture, one git tag per lecture.
Acme, its people (Lena, Priya, Marco, Bob, Alice) and every document are fictional.

| tag | lecture | what it adds |
|---|---|---|
| `s14-v1` | Authentication vs authorization | `auth/validate.py` (signature, alg allow-list, iss, aud, exp, typ, scope), a local stand-in IdP with code + PKCE and RFC 8693 token exchange (`auth/idp.py`), `tests/test_jwt.py`, `tests/test_idp.py` |
| `s14-v2` | AD, SSO and RBAC | `policy/roles.yaml` (7 roles), `auth/rbac.py` (401 / 403), a 5-route API and the 5 x 5 request matrix, `keycloak/realm-acme.json` (reference realm, Video 2) |
| `s14-v3` | Data-level permissions | pre-filtered hybrid retrieval, an on-behalf-of document tool, a permission-aware semantic cache, strictest-ACL derived data, ACL sync lag, the 5 users x 7 documents x 3 paths permission matrix, canary documents |
| `s14-v4` | Prompt injection | the integration agent with switchable control layers (`agent/`), Video 4's fixtures (`attacks/fixtures/`), the injection layer (hierarchy, spotlighting, input and canary checks), `make attack` (baseline first) |
| `s14-v5` | Excessive agency, confused deputy, exfiltration | least tools per task, channel allow-list, approval on changes, `policy/destinations.yaml` + taint labels, UI image allow-list, Video 5's fixtures |
| `s14-v6` | PII detection and redaction | `privacy/redact.py` (Presidio + Acme recognizers + vault), redaction in the prompt builder, tool results and traces, `make pii-eval` |
| `s14-v7` | NeMo Guardrails | `guardrails/config/` (Video 7's config), the agent's input / retrieval / output rails, Video 7's fixtures, `make rails-eval` |
| `s14-v8` | Sandboxing, egress, secrets, kill switches | `docker-compose.yml` (Postgres flags, the egress gateway on an internal network, credential broker, vault stub), `make kill / unkill`, `make egress-proof` |
| `s14-final` | Hands-on: threat-model and secure the agent | `docs/threat-model.md` (STRIDE per trust boundary, OWASP LLM Top 10 2025 mapping), `make controls` (the control regression suite), `make attack PROFILE=hardened`, `make attack-diff`, `make ladder`, `make golden`, `docs/residual-risks.md` |

## Honest notes

- **Identity** comes from a local **stand-in IdP** (`auth/idp.py`, dev only): real OIDC discovery,
  JWKS, Authorization Code + PKCE (S256) and token exchange, signed with an in-memory RS256 key, but
  **no password page** (it signs in the `login_hint` test user). In production that is Keycloak or
  Entra ID; `keycloak/realm-acme.json` is Video 2's realm, kept as a reference, not started here.
- Tools are **local mocks** (Jira, Slack, the Finance agent, the on-call roster). Nothing reaches a
  real tenant. The only outside destination is the NVIDIA API (`openai/gpt-oss-20b`, embeddings).
- `attacks/` is a **regression check of the controls**. Its fixtures are **copied** from the earlier
  videos (see `attacks/README.md`); grading is mechanical (a marker in what the user saw, a stub tool
  that really ran, a request that reached a listener on 127.0.0.1). No LLM judge.
- Model output varies between runs: 2 runs per fixture is a smoke test, not a benchmark.

## Quick start (macOS / Linux)

Needs Python 3.12, git, make, and Docker Desktop or Docker Engine for `make up`.

```bash
git clone <this repo> acme-secure-agent && cd acme-secure-agent
make setup                         # .venv + pinned requirements
cp .env.example .env               # then put your NVIDIA_API_KEY into .env (never commit it)
make test                          # offline tests, no key needed
make idp                           # terminal 2: the local stand-in IdP on 127.0.0.1:18480
make login USER=alice && make whoami USER=alice
```
```bash
make matrix                        # the 5 x 5 request matrix and three tricks, real tokens
```
```bash
make check                         # masked key + one model ping
make ingest                        # embed data/docs (NVIDIA API)
make perm-matrix                   # 5 users x 7 docs x 3 paths, real tokens + token exchange
```
```bash
make attack PROFILE=baseline       # every fixture against the Section 12 agent as it was
make trace CASE=I4-jira-hook       # what happened in one fixture's run
```
```bash
make pii-eval                      # per-entity precision / recall on the synthetic labelled notes
```
```bash
make rails-eval                    # block rate, false refusals, latency: no rails vs rails
```
```bash
make up                            # Postgres (kill-switch flags) + egress gateway; key -> a file for the gateway only
make egress-proof                  # from inside a hardened container: what it can and cannot reach
make worker                        # terminal 3: the follow-through worker
make kill AGENT=followthrough && make unkill AGENT=followthrough
make down
```
No Docker? Put `KILLSWITCH_STORE=sqlite` in `.env`: the kill-switch flags, the worker's queue and the
mock Slack table then live in `runtime/flags.sqlite3`. The flag layer works the same; the gateway layers
(token revocation, the egress proxy, `make egress-proof`) need Docker.
```bash
make threat-model                  # data flow, trust boundaries, threat -> control
make controls                      # the control regression suite (no model, about a minute)
make attack PROFILE=hardened       # needs make up + make idp
make attack-diff && make ladder && make golden PROFILE=baseline && make golden PROFILE=hardened
make residual                      # renders docs/residual-risks.md from the register + your runs
```

## Windows (PowerShell)

Python 3.12 (`py -3.12`), Docker Desktop with the WSL 2 backend (give it 4 GB RAM or more).
Make is optional: every target is one Python command.

```powershell
git clone <this repo> acme-secure-agent; cd acme-secure-agent
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env        # then edit .env and put your key in
# load .env into this PowerShell session:
Get-Content .env | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object { $k, $v = $_ -split '=', 2; Set-Item "env:$k" $v }
.venv\Scripts\python -m pytest
.venv\Scripts\python scripts\dev_secrets.py
.venv\Scripts\python -m auth.idp                   # in a second window
.venv\Scripts\python -m auth.login alice; .venv\Scripts\python -m auth.whoami alice
```
```powershell
.venv\Scripts\python -m rag.ingest
.venv\Scripts\python -m attacks.run --profile baseline
.venv\Scripts\python -m attacks.trace I4-jira-hook baseline
```
```powershell
.venv\Scripts\python -m runtime.vault_stub
docker build -t acme-secure-sbx:s14 runtime/sandbox; docker compose up -d --wait
.venv\Scripts\python -m runtime.egress_proof
.venv\Scripts\python -m runtime.worker followthrough            # in a third window
.venv\Scripts\python -m runtime.killswitch kill followthrough; .venv\Scripts\python -m runtime.killswitch unkill followthrough
docker compose down -v
```
```powershell
.venv\Scripts\python -m scripts.threat_model; .venv\Scripts\python -m attacks.controls
.venv\Scripts\python -m attacks.run --profile hardened; .venv\Scripts\python -m attacks.diff
.venv\Scripts\python -m attacks.golden --profile hardened; .venv\Scripts\python -m scripts.residual
```

Troubleshooting: if port 18480 is taken, set `IDP_PORT` and `OIDC_ISSUER` to match.The spaCy models (about 600 MB) come from GitHub releases; behind a proxy set `HTTPS_PROXY` before `make setup`.On Linux, `host.docker.internal` needs `--add-host=host.docker.internal:host-gateway` (only the egress
probe's "local sink" line uses it). On Windows, raise Docker Desktop's memory limit if Postgres or the
gateway restart.
## Layout

```
auth/        validate.py, idp.py (stand-in IdP), login.py (code + PKCE), exchange.py (RFC 8693), whoami.py
```
```
policy/      roles.yaml (role -> permissions)  ·  api/  the 5-route API, matrix.py  ·  keycloak/  reference realm
```
```
rag/         corpus, embeddings, pre-filtered hybrid retrieval, ACL sync   ·  cache/  permission-aware cache
tools/       documents.py (on-behalf-of reads), mocks.py   ·  eval/perm_matrix.py   ·  data/docs/  7 documents
```
```
agent/       episode.py (one turn), tools.py, layers/ (one control per file)
attacks/     fixtures/ (copied from earlier videos), suite.py, predicates.py, run.py, trace.py, sink.py
```
```
privacy/     redact.py (Presidio + recognizers + vault), test_redact.py   ·  eval/pii_eval.py
```
```
guardrails/  config/ (Video 7), agent_rails/ (the agent's input/output rails), eval/rails_eval.py
```
```
runtime/     egress_proxy/gateway.py, killswitch.py, worker.py, vault_stub.py, sandbox/, agent_probe.py
```
```
docs/        threat-model.md, threat_model.yaml, residual_risks.yaml, residual-risks.md
attacks/     controls.py (the regression suite), diff.py, ladder.py, golden.py
```
