# Optional live check — repeat the drill against a real gateway

**Status: PENDING — owner approval required. Not run.** Nothing in this folder has been executed, and no paid API
was called while building this lab. Everything else in the lab is a simulation with a FAKE provider.

## What it would show
That the same control loop (shadow → canary → halt → flag rollback → recovery checks, with budgeted retries and
per-tenant caps) behaves sensibly with real latency and real provider errors, and that the per-tenant cost the
ledger computes matches the gateway's own spend log.

## What you need (each item requires explicit approval)
- A model gateway you control, e.g. the LiteLLM proxy from Section 15 Video 6 (`acme-agent-evals`, tag `s15-v6`),
  running locally or in a sandbox project — never a shared production gateway.
- Two model aliases standing in for v1 and v2, and **virtual keys per synthetic tenant with hard budgets**
  (Video 6 showed team keys with budgets and rate limits). Set an account-level spend limit at the provider too.
- A fault proxy between the gateway and v2 that can add delay or return 5xx (Video 5's chaos proxy, `s15-v5`).
- Synthetic prompts only (e.g. the Acme golden-set questions); no real user data.

Docker note: Video 6 ran LiteLLM with Postgres in Docker. On the owner's machine the shared Docker VM (~8 GB) runs
other workloads; do not start containers there without the owner's say-so. A disposable cloud VM or another
machine is the safer place.

## Steps (sketch)
1. Start the gateway; create four virtual keys with budgets (e.g. EUR 0.20 each) and one platform key for shadow.
2. Write a thin adapter so `relsafe` sends each attempt to the gateway instead of `FakeProvider.start` (keep the
   ledger, budget guard, flag and canary logic unchanged; record real latency and the gateway's cost header).
3. Run 10–15 minutes of low-rate synthetic traffic (≤ 1 request/s): 3 min shadow, then canary at 25 %.
4. At minute 8, tell the fault proxy to delay 50 % of v2 calls past the client timeout.
5. Record: halt time and rule, rollback, recovery checks, attempts per request, per-key spend from the gateway's
   spend log vs the ledger.
6. Stop all processes; revoke the virtual keys.

## Expected cost (estimate — verify current prices before running)
At ≤ 1 request/s for 15 minutes ≈ 900 requests of ~1,000 input + ~300 output tokens with a small hosted model,
the token cost is typically well under one US dollar, but it depends entirely on the model and provider; set the
provider spend limit before starting and treat the estimate as unverified.

## What to write down
Real latency distributions replace the simulated ones, so thresholds may need re-justifying (redo
`THRESHOLDS.md` §1–5 with real baselines). Label every timing in your notes as **measured** and keep it separate
from the simulated drill.
