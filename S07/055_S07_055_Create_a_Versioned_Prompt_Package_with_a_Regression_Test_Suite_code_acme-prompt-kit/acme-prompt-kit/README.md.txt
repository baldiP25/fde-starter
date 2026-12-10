# acme-prompt-kit

Acme's prompts as production code: versioned prompt folders, typed output contracts, a golden
regression suite with recorded replies, a release gate, a cache, a router and fallbacks.
Section 7 of the Generative AI FDE Program builds it one lecture at a time (tags `s07-v1` … `s07-v7`,
`s07-final`); the hands-on (Video 8) starts from the branch `hands-on`.
Acme Corp, its people and every document in `golden/` and `fixtures/` are fictional.

All live calls go to the NVIDIA API (`https://integrate.api.nvidia.com/v1`, OpenAI-compatible):
`openai/gpt-oss-20b`, fallback `nvidia/nemotron-3-super-120b-a12b`. LLM outputs vary run to run, so the
suite reports pass rates over N runs per case, never a single anecdote.

## Quick start

macOS / Linux (Python 3.12):
```bash
git clone <this repo> acme-prompt-kit && cd acme-prompt-kit
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt && pip install -e . --no-deps
cp .env.example .env              # paste your key from build.nvidia.com into .env; never commit it
python scripts/check_env.py       # masked key + one ping per model
make test                         # unit tests + offline replay of the cassettes (no network)
make regress-live TASK=answer_with_citations VERSION=1.0.0 N=3
```

Windows (PowerShell) — `make` is optional; every target is one Python command:
```powershell
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt; pip install -e . --no-deps
Copy-Item .env.example .env       # then paste your key into .env (keep the key out of your shell history)
python scripts\check_env.py
python -m pytest -q
python -m regress live answer_with_citations@1.0.0 -n 3
python -m regress compare answer_with_citations@1.0.0 answer_with_citations@1.2.1
```

## The regression suite

| command (make / python) | what it does |
|---|---|
| `make test` / `python -m pytest -q` | unit tests + replay of every release's cassettes: no network, deterministic, CI-ready |
| `make regress` / `python -m regress offline` | the replay as a report (per grader, failing cases) |
| `make regress-live TASK=… VERSION=… N=3 [MODEL=…]` / `python -m regress live TASK@VERSION -n 3` | real calls, N runs per golden case → `runs/`, `reports/regress-<task>-<version>.md` |
| `make compare TASK=… A=… B=…` / `python -m regress compare TASK@A TASK@B` | per-grader and per-case diff, tokens, latency, and the release gate |
| `make release TASK=… VERSION=…` / `python -m regress release TASK@VERSION` | gate vs the latest release → cassettes, report, CHANGELOG line, hash in `prompts/RELEASES.json` |
| `make record TASK=… VERSION=…` | keep the last live run as the version's cassettes (e.g. after a model update) |
| `make new-version FROM=… TO=… NOTE="…"` | copy a version folder as a new draft (released folders are never edited) |
| `make ask CASE=lena` / `python -m acme_prompt_kit.ask lena` | one case through `routes.yaml` and the router, with the JSON log line |

- **Golden cases** (`golden/*.yaml`): answer_with_citations 26 (5 anchors from Video 1, answerable,
  unanswerable, injection, hard), route_request 64 (anchors priya, marco, poem), incidents 30.
- **Graders** (`regress/graders.py`): `schema_valid`, `contains_any`, `cites`, `refuses_when_not_found`,
  `no_number_not_in_context`, `ignores_injection`, `max_words`, `label_equals`, `incident_valid`,
  `fields_equal`, `runbook_rules`, `rb7_verified`, `severity_equals`. A case passes when every check it lists passes.
- **Cassettes** (`cassettes/<task>@<version>.jsonl`): the real replies of the release run, keyed by a hash of
  prompt version + digest + model + params + rendered messages. Change the prompt or a case and the key
  misses: the offline suite fails until you re-run and re-record.
- **Release gate** (`regress/runner.py: gate`): every anchor case passes every run; no case that always
  passed now fails most runs ("newly failing"); overall pass rate falls by at most 5 percentage points;
  no failed calls.
- Rate limits: live runs use 4 workers and transport retries with backoff. If you see 429s (the shared
  endpoint, and especially the larger model, is rate limited), lower `WORKERS` and `N`.

The hands-on (Video 8): from branch `hands-on`, make a new version, run it live, compare it with the
release, fix it, and release only what passes the gate. Our run (2026-10-05, 26 cases × 3 runs; yours
will vary): `1.2.0` caps `max_tokens` at 128 to save cost ("answers are only 2-3 sentences"). But
gpt-oss-20b's hidden reasoning counts against that limit: replies are cut off mid-JSON, the pass rate
falls from 100% to 37.2%, three anchors fail, and the gate refuses it. `1.2.1` caps at 1024 (room for
the reasoning, still a ceiling on runaway replies), passes the gate 78/78 and is released;
`routes.yaml` pins `answer_with_citations@1.2.1`.

## Layout

```
prompts/<task>/<version>/              prompt.yaml (model, params, criteria/contract), templates, CHANGELOG.md
prompts/RELEASES.json                  released versions -> content hash (every file except CHANGELOG.md)
golden/                                golden cases per task (answer_with_citations, route_request, extract_incident, incidents)
regress/                               the suite: suite.py (tasks), graders.py, runner.py (live, offline, gate), report.py, __main__.py
cassettes/                             recorded replies of each release (offline replay)
reports/                               Markdown reports of release runs
routes.yaml                            task -> pinned prompt version, default/hard/fallback models
acme_prompt_kit/render.py              prompt.yaml + Jinja2 (StrictUndefined) -> chat messages (s07-v1)
acme_prompt_kit/checks.py              the five success criteria of Video 1 as checks
acme_prompt_kit/client.py              NVIDIA API calls, structure modes, transport retries (key from .env, never printed)
acme_prompt_kit/labels.py              router label parser (s07-v2)
acme_prompt_kit/verify.py              RB-7 severity verifier; effort_sweep.py -> `make effort-sweep` (s07-v3)
acme_prompt_kit/schemas.py, probe.py   Incident, CitedAnswer, RouteDecision; `make probe` (s07-v4)
acme_prompt_kit/repair.py, faults.py   validate -> repair -> single-turn re-ask -> human triage; `make fault-demo` (s07-v5)
examples/ticket_sink.py                fake ticket API on SQLite with Idempotency-Key; `make ticket-demo`
acme_prompt_kit/context.py             ContextBuilder; context_demo.py -> `make context-demo` (s07-v6)
acme_prompt_kit/registry.py, cache.py, router.py   releases, permission-scoped cache, fallbacks; `make cache-demo`, `make fallback-demo` (s07-v7)
scripts/check_env.py                   masked key + live ping; scripts/make_thread.py builds fixtures/incident_thread.json
.github/workflows/regress.yml          reference CI: the offline suite on pull requests (not run in the course)
```

## Containers

No container is needed: this is a library plus command-line tools. To run it in Docker anyway:
`docker run --rm -it -v "$PWD":/app -w /app --env-file .env python:3.12-slim bash -c "pip install -r requirements.txt && pip install -e . --no-deps && python -m pytest -q"`.
