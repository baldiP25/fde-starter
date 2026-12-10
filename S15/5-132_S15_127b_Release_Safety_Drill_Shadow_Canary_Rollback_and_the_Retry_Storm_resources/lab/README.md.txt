# Lab: a release-safety drill (S15 8b)

You complete `relsafe`, a small **simulated** serving stack, and use it to rehearse a release end to end:
**shadow** a new model/prompt version on synthetic multi-tenant traffic, **canary** it against the control,
**inject provider failures** (hangs/timeouts, errors, overload), **detect retry amplification**, **halt and
roll back with a feature flag**, **attribute cost per tenant** (retries and failed attempts included) with
**enforced budget caps**, and **prove recovery** with six checks. You justify every threshold in `THRESHOLDS.md`
with numbers you measure, including the false-alarm rate of your own canary rule over 100 seeds.

Everything is offline, deterministic and synthetic. The provider is a **fake** (no network, no model, no keys,
no Docker). Every drill time is **SIMULATED** clock time from a discrete-event simulation: a 40-minute drill runs
in about 0.3 s of wall-clock time on the machine that recorded the video (measured; yours will differ).
Prices in `fixtures/prices.json` are **illustrative**, not any vendor's list.

Estimated time: about 3 hours (plus 45 min for `TRANSFER.md`).

## Setup (pinned; these exact versions were installed and run on 2026-11-03)

```
requirements.txt:  pytest==9.2.0  iniconfig==2.3.1  packaging==26.3  pluggy==1.7.0  Pygments==2.21.0
Python 3.12.14 (3.10+ should work: the package uses only the standard library)
```
macOS / Linux:
```bash
cd lab
python3.12 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
```
Windows (PowerShell) — written, not run on Windows:
```powershell
cd lab
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run

```bash
LAB_TARGET=starter  python -m pytest -q          # your work (the default when LAB_TARGET is unset): 78 failed, 8 passed
LAB_TARGET=solution python -m pytest -q          # the reference: 86 passed
LAB_TARGET=broken   python -m pytest -q          # retry budget never checked: 5 failed
LAB_TARGET=broken-rollback python -m pytest -q   # rollback leaves users on v2: 7 failed
LAB_TARGET=broken-costs    python -m pytest -q   # ledger forgets retries: 8 failed
python tools/make_broken.py                      # regenerate the three broken workspaces from solution/
```
PowerShell: `$env:LAB_TARGET="starter"; python -m pytest -q`.

`tests/conftest.py` imports `relsafe` from `<LAB_TARGET>/relsafe/` only and stops the session if the import
resolves anywhere else, so a starter run never silently uses `solution/`.

Use the CLI while you work (point `PYTHONPATH` at your workspace; PowerShell: `$env:PYTHONPATH="starter"`):
```bash
export PYTHONPATH=starter
python -m relsafe drill --retry naive     # the storm: today's naive retry policy
python -m relsafe drill                   # your budgeted retries (default)
python -m relsafe drill --json run.json   # full result, including 30-s buckets for charts
python -m relsafe costs                   # cost per tenant: retries, retry EUR, EUR per 1k good, caps, throttles
python -m relsafe thresholds              # measured baseline, error budget, smallest detectable bad rate per step
python -m relsafe falsealarm --seeds 100  # your canary rule over 100 seeds: A/A, a subtle regression, the fault (~2 min)
```
`drill` exits 0 when the candidate is promoted or still ramping, 1 when it was halted AND recovery was verified,
3 when it was halted but recovery was never verified.

## What you implement (`starter/relsafe/`, 14 TODOs)

| Part | File | TODOs | Tests |
|---|---|---|---|
| 1 Flags | `flags.py` | 1–4: SHA-256 bucketing, sticky ramp, `set_percent` guards, idempotent `rollback` | `test_01_flags.py` (13) |
| 2 Retries | `retry.py` | 5–6: budget deposit; `on_failure` (retryable kinds, max attempts, budget, full jitter, Retry-After, deadline) | `test_02_retry.py` (16) |
| 3 Cost + caps | `ledger.py`, `budget.py` | 7–11: charge every attempt (shadow → platform), outcomes, windowed spend; admit/throttle/deny with reservations; settle | `test_03_cost_budget.py` (12) |
| 4 Shadow + canary | `shadow.py`, `canary.py` | 12–13: shadow summary; the three halt rules | `test_04_shadow_canary.py` (15) |
| 5 Recovery | `recovery.py` | 14: six recovery checks | `test_05_recovery.py` (9) |
| all | `sim.py`, `cli.py` (given) | — | `test_06_drill_end_to_end.py` (14, cumulative) |
| given | `stats.py`, `provider.py`, `traffic.py`, `report.py` | — | `test_00_given.py` (7, pass on the starter) |

Then fill in `starter/THRESHOLDS.md` (rubric items 5–6). `solution/THRESHOLDS.md` is a worked example; write
your own with your own measurements.

## Fixtures (all synthetic)

- `fixtures/scenario.json` — seed, 40 simulated minutes, deadline 12 s, attempt timeout 5 s, SLO 99.5 %, the two
  versions (v1 = assistant-v1 on acme-chat, v2 = assistant-v2 on acme-chat-2), provider capacities, the flag,
  the plan (10 min shadow at 20 %, canary 5 → 25 → 50 → 100 %, checks every 30 s), decision thresholds, the
  injected fault (v2 endpoint: 50 % of attempts hang from 25:00 to 35:00) and recovery settings.
- `fixtures/tenants.json` — four fictional Acme teams (hr-assistant, it-incident, finance-batch, sales-faq) with
  request rates, token sizes and illustrative hourly caps.
- `fixtures/prices.json` — illustrative EUR per 1M tokens for two fictional model deployments.

## Expected artifacts

- Your `starter/relsafe/*.py` passing all 86 tests: `LAB_TARGET=starter python -m pytest -q` → `86 passed`.
- `starter/THRESHOLDS.md` filled in with your own commands and outputs.
- Optional: `drill --json` outputs for the naive and budgeted runs, and your falsealarm output.

## Debugging hints

- Determinism: never use `hash()` or unseeded `random` in your code; the flag bucket is SHA-256 of `"<flag>:<key>"`.
- `rollback()` must change what `variant()` returns on the very next call; the drill counts any candidate request
  that arrives after the rollback (`flag_off` check).
- In `on_failure`, check the budget BEFORE drawing the jitter, and spend the token only when you really retry.
- `spent(since=...)` includes a charge recorded exactly at `since` (bisect_left).
- `admit()` must reserve only on "allow"; `settle()` must never drive a reservation below zero.
- `decide()` uses `recent` (short window) for the two guards and the long-window `canary` for the z-test.
- A test that fails with `NotImplementedError: TODO n` tells you which TODO it needs.
- Times printed by the drill are `[sim mm:ss]`: simulated, not wall-clock.

## Verified facts used (checked 2026-11-03 with the official pages)

| Fact | Source | Version / date |
|---|---|---|
| Per-request retry budget "up to three attempts"; per-client retry ratio below 10 % | https://sre.google/sre-book/handling-overload/ | Google SRE book (online), checked 2026-11-03 |
| Retries multiply across layers (product of attempts per layer; 4^3 = 64 example); randomized exponential backoff; server-wide retry budget | https://sre.google/sre-book/addressing-cascading-failures/ | as above |
| Canary vs control comparison; time confounds before/after; false positives/negatives; SLIs as canary metrics | https://sre.google/workbook/canarying-releases/ | SRE Workbook (online) |
| gRPC `maxAttempts`, exponential backoff with ±20 % jitter, `retryThrottling` (`maxTokens`, `tokenRatio`: −1 per failure, +tokenRatio per success, retries pause below half) | https://grpc.io/docs/guides/retry/ | page as of 2026-11-03 |
| Finagle `RetryBudget` (ttl, minRetriesPerSec, percentCanRetry; leaky token bucket) | https://twitter.github.io/finagle/guide/Clients.html | page as of 2026-11-03 |
| Jitter, amplification across layers, token-bucket retry limiting (M. Brooker, 2019) | https://builder.aws.com/content/3EumjoZascWd1oZiEgL8ORlv3qE/timeouts-retries-and-backoff-with-jitter (moved from aws.amazon.com/builders-library) | published 2019-12-05 |
| Envoy request mirroring is "fire and forget"; `-shadow` host suffix; `runtime_fraction` | https://www.envoyproxy.io/docs/envoy/latest/api-v3/config/route/v3/route_components.proto | "latest" docs as of 2026-11-03 |
| OpenFeature: CNCF incubating project; evaluation context targeting key used for targeting and fractional evaluation (consistent bucketing) | https://openfeature.dev/specification/ and /specification/sections/evaluation-context | no spec version shown on the page |

The lab's retry-budget rule, halt rules, recovery checks and billing model are this course's own teaching designs,
informed by these sources; nothing is copied beyond short phrases.

See `RUBRIC.md`, `PROOF.md` (what was actually run), `TRANSFER.md`, and `optional-live/README.md` (real gateway,
pending approval).
