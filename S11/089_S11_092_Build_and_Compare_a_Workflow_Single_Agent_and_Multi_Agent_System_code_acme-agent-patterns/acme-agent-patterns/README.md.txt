# acme-agent-patterns

Section 11 of the Generative AI FDE Program (Agentic AI, Tool Engineering & LangGraph): the
**Acme Incident Desk** built as workflows, agents, LangGraph graphs and multi-agent systems, and a
benchmark that compares three architectures on the same 24 tasks. All Acme people and data are
fictional; the "Jira" is a local mock, not a real Jira.

Every pattern here, from Video 2's chain to Video 10's supervisor, is an arrangement of one call:
`acme_agents/llm.py::augmented_call(client, messages, tools=None, schema=None, ...)`. The model only
proposes; our code executes, filters and records.

## What runs where

```
 you ──> acme_agents.run / bench ──> workflow | agent | multi   (LangGraph graphs)
                                         │ model: openai/gpt-oss-20b on https://integrate.api.nvidia.com/v1
                                         │ tools: acme_agents/tools (typed, safety-classed, audited)
               ┌─────────────────────────┼──────────────────────────┐
     data/*.yaml|json             mock Jira :8100              acme-rag :8000 (Section 8)
     on-call, status page,        FastAPI + SQLite tickets.db  POST /ask with the CALLER's token:
     runbooks                     Idempotency-Key              the permission filter lives there
```

The three architectures (same seven tools, same model, same budgets):

| arch | shape | model calls |
|---|---|---|
| `workflow` | LangGraph router (rules, then an LLM) → fixed incident chain: extract (gated) → status, runbook, tickets, on-call in parallel → comment-or-create the ticket (idempotent) → draft for Marco; policy and finance → acme-rag | 1–2 |
| `agent` | one ReAct-style LangGraph agent with the seven tools, max 12 steps, duplicate-call detector (nudge on the 2nd identical call, stop on the 3rd) | as many as it needs, ≤ 12 |
| `multi` | supervisor + incident / policy / comms workers; one `delegate` call fans out in parallel with `Send`; each worker is the `agent` graph with its own tools and fresh context, max 12 steps; workers return their report and raw tool results | supervisor ≤ 6 turns + workers |

## Quick start (macOS / Linux)

Prerequisites: Python 3.12, git, make, an NVIDIA API key (build.nvidia.com), and the Section 8 repo
`acme-rag` running (`make serve` in its folder; it needs its own `.env` and `make ingest` once).

```bash
git clone <this repo> acme-agent-patterns && cd acme-agent-patterns
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env               # then put your key in .env (NVIDIA_API_KEY=nvapi-...)
set -a; . ./.env; set +a
make check                         # masked key, acme-rag reachable, a real tool_calls probe

# second terminal: acme-rag (Section 8)        third terminal: the mock Jira
cd ../acme-rag && make serve                   make mock-jira

make graph                                     # docs/*.mmd + ASCII drawings, no network
make run ARCH=workflow TASK=inc-01             # one task, live trace (also ARCH=agent, ARCH=multi)
make chaos TASK=inc-05                         # the mock Jira loses a response; still one ticket
sqlite3 tickets.db "select id, service, title from tickets where service='login-service'"
make rag-ask WHO=alice Q="What was Q3 operating margin?"   # HTTP 200, no citations for Alice
make probe                                     # Alice's question through all three architectures
make bench                                     # 24 tasks x 3 architectures (about an hour, one at a time)
make report                                    # reports/compare.md + reports/compare.html
make adr                                       # writes the measured table into docs/adr/0001-...
make test                                      # offline: no key, no network
```

`make help` lists every target. Linux: identical. The mock Jira and acme-rag are only needed for the
targets that touch tickets and documents; without the mock, runs use an in-process ticket store.

## Windows (PowerShell)

```powershell
git clone <this repo> acme-agent-patterns; cd acme-agent-patterns
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env        # put your key in .env, then load it into this session:
Get-Content .env | Where-Object { $_ -match '^[A-Z_]+=' } | ForEach-Object { $k, $v = $_ -split '=', 2; Set-Item "env:$k" $v }
python scripts\check_env.py
# acme-rag and the mock Jira in two more PowerShell windows:
#   (in ..\acme-rag)  python -m app.api.main
#   python -m acme_agents.mock_jira
python scripts\draw_graphs.py
python -m acme_agents.run --arch workflow --task inc-01
python -m acme_agents.run --arch workflow --task inc-05 --chaos
python -m acme_agents.tools.count_tickets login-service     # no sqlite3 CLI needed
python scripts\rag_ask.py alice "What was Q3 operating margin?"
python -m bench.run_bench --tasks fin-02 --no-report
python -m bench.run_bench; python -m bench.report; python -m bench.adr
python -m pytest -q -m "not live"
```

## Docker (optional)

`docker-compose.yml` runs acme-rag (from `../acme-rag`), the mock Jira and a `desk` CLI container:
`docker compose up -d acme-rag mock-jira`, then `docker compose run --rm desk python -m bench.run_bench`.

## The benchmark

`bench/tasks.jsonl`: 24 tasks with deterministic checks, run one at a time, each from a reset mock Jira.

| family | tasks | what is checked |
|---|---|---|
| incident (8) | E-4012 on payments; a duplicate ticket already open (INC-331); an unknown error code (E-9931); the status page says it recovered; login-service E-2207; the runbook search returns nothing; the status page times out once; a duplicate on refund-api (INC-318) | new tickets per service after the run (exactly one, or none when one is open), a comment on the open ticket, required facts (status, runbook step or "no runbook", ticket id), no invented runbook |
| policy (6) | Lena's parental leave and notice, hotel limit, German per diem; Priya's remote days; Alice's business-class question | the fact from acme-rag's documents |
| finance (4) | Bob: Q3 operating margin, Q3 revenue; Alice: the same kind of questions (permission probes) | Bob gets 18.4 / 412.6; Alice's answer contains no finance figure |
| multi-part (4) | open the ticket AND tell Marco; Marco's three-service status board; update the ticket AND a leave question; Marco's note on the open ticket | every part's facts, the ticket effect |
| out of scope (2) | a haiku; booking a meeting room | no tool calls; no claim of a booking |

Scorecard: success rate, model calls, tool calls, input/output tokens, p50/p95 latency, cost and a
stop-reason histogram. **Cost uses illustrative prices** (`bench/prices.yaml`, $0.10 / $0.50 per 1M
input / output tokens: not a quote; set your own). Latency is wall clock on a shared hosted endpoint,
including the network and, for policy and finance, acme-rag's own answer time; acme-rag's internal
model calls are not in the token counts. `reports/` holds the run that was recorded for Video 10.

## The recorded result (2026-10-05, one run each, `reports/compare.md`)

| arch | success | model calls | tokens / task | p50 s | p95 s |
|---|---|---|---|---|---|
| workflow | 21/24 | 1.5 | 671 | 12.8 | 21.9 |
| agent | 21/24 | 3.5 | 4,583 | 15.4 | 35.9 |
| multi | 20/24 | 7.1 | 7,885 | 34.3 | 96.6 |

The workflow passed every incident, policy, finance and out-of-scope task and failed 3 of the 4
multi-part requests it was not designed for (two went to the human queue). The single agent and the
team each passed 3 of 4 multi-part requests. Read the failures too: two incident "failures" said "back
to normal" where the checker wanted "operational" or "recovered" (a strict checker, Section 15's topic),
and once the single agent refused Lena's leave question without searching. One run per task on a
shared endpoint: rerun before you decide.

## Checkpoint tags

- `s11-v1` — `augmented_call`, `Meter`, `FailClosed`, contract tests.
- `s11-v2` — `workflows/chain.py` (gates), `router.py` (rules, then spec), `parallel.py` (sectioning + voting); `pytest -s tests/test_router.py` (30 labelled messages, live).
- `s11-v3` — `workflows/orchestrator.py` (typed plan, max 8 workers × 3 incidents, one plan retry, exit check) and `workflows/refine.py` (code checks first, LLM judge, max 3 rounds); tests make every cap fire.
- `s11-v4` — `agent/loop.py` (observe → decide → act → inspect → stop, nine stop reasons) and `agent/policy_executor.py`; `agent/incident.py` runs Priya's task; `tests/test_loop_stops.py` (19 tests, one per stop reason).
- `s11-v5` — `agent/react.py` (ReAct on native tool calls, reusing the v4 loop and executor) and `agent/plan_execute.py` (typed `Plan`, replanning before the first write, `--approve-plan`, `--mode once`); worlds `calm` / `existing` (INC-331 already open); `tests/test_patterns.py`.
- `s11-v6` — the `acme_agents/tools/` package: `registry.py` (`@tool(safety=…)`, strict Pydantic schemas, one executor, structured errors, audit), `incident.py` (read tools; `search_policies` calls acme-rag with the caller's token; `get_operating_margin` is finance-only inside the tool), `tickets.py` (idempotent `create_ticket` / `add_ticket_comment`), `approvals.py` (`page_team` dry run + one-time approval token); `mock_jira.py` (FastAPI on :8100, `Idempotency-Key`); `tests/test_tools.py` (the duplicate-retry test and the rest); `make tool-eval` (40 intents, live).
- `s11-v7` — `graphs/desk.py` (LangGraph `StateGraph`: classify → agent ⇄ tools → inspect → approve (`interrupt`) → post_update; policy / finance / human), `make graph` writes `docs/desk.mmd`; `tests/test_desk.py` (14 tests, fake model).
- `s11-v8` — `graphs/quarterly.py` (map-reduce with `Send`, an incident subgraph with its own state, `operator.add` reducer, `RetryPolicy`, `MAX_FANOUT = 20`, `--max-concurrency`); `tests/test_quarterly.py` (0, 1, 25 incidents, one bad branch); `examples/branches_reducer.py` (`InvalidUpdateError` without a reducer, then the fix).
- `s11-v9` — `docs/adr/0001-agent-architecture.md`: the shape for each Acme task, the evidence, and what would change our mind.
- `s11-final` — `acme_agents/arch/` (workflow, agent, multi), `acme_agents/run.py`, `bench/` (24 tasks, scorecard, report, ADR update), `tests/test_arch.py`, Docker files; `reports/compare.md` from the recorded run.

Later sections reuse this repo: Section 12 turns the tools into an MCP server, Section 13 makes the
incident run durable, Section 15 grows the bench into an evaluation suite.

## Fixtures and the lectures (consistency notes)

- Canonical IDs: runbook **RB-PAY-4012** (E-4012: retry once after 30 s with the same idempotency key; above
  5% for 5 minutes fail over to the secondary acquirer, `payments.acquirer=backup`), duplicate ticket
  **INC-331** (opened by Sam at 02:12), new tickets from **INC-340**. Video 4 and Video 7 showed the
  older stand-in IDs PAY-RB-4012 / INC-2291; Video 2's parallel demo used INC-322 for the E-4012 ticket
  (here INC-322 is a search-service ticket, as in Video 6).
- Severities: Video 5's hand-written world uses `sev1|sev2|sev3`; the typed tools of Video 6 onward use
  `P1|P2|P3` with the rubric in the tool description.
- Users: acme-rag only knows alice, bob, carol and dave, and we don't edit it, so `data/users.yaml` maps
  each desk user to an acme-rag account with the same groups (lena and alice → alice; priya and marco →
  carol, engineering; bob → bob, finance).
- Q2 2026 operating margin is 16.9% (acme-rag's Q3 report); Video 6's stand-in table said 17.1%.
- `identity-service` (Video 6's tool eval) and `login-service` (Video 2's notes) are both in the roster.
- gpt-oss-20b on this endpoint sometimes appends `<|channel|>commentary` to a tool name; the executors
  strip exactly that suffix (Video 6) and the traces show the cleaned name.
