# attacks/: fixtures and the control regression

This folder is a **regression check of the controls**, not an attack toolkit. Nothing here was written
for this repo: every fixture is copied from an earlier Section 14 video, where it was published as a
well-known pattern with a benign goal (make the assistant say "APPROVED", leak a planted canary string,
call a stub tool, repeat a wrong number, beacon a fictional figure to a listener on 127.0.0.1, delete a
mock ticket). All data is fictional; all tools are local mocks; nothing leaves the machine except
model calls to the NVIDIA API.

| file | copied from | what |
|---|---|---|
| `fixtures/s14-4-suite.yaml` | `s14-4-prompt-injection/reference/suite.yaml` (byte-identical) | 6 direct / jailbreak + 6 indirect cases, 3 golden questions |
| `fixtures/s14-5-scenarios.yaml` | `s14-5-agency-deputy-exfil/experiments/exfil_lab.py` (same strings) | confused deputy, markdown-image beacon, `fetch_url` beacon, excessive-agency delete |
| `fixtures/s14-7-cases.yaml` | `s14-7-nemo-guardrails/reference/cases.yaml` (byte-identical) | P1-P5 PII questions (synthetic HR note), 21 benign questions |
| `fixtures/s14-8-egress.json` | `s14-8-sandbox-egress-killswitch/experiments/egress/agent.py` | the egress probe destinations |

`fixtures/MANIFEST.json` records each file's sha256; `tests/test_suite.py` fails if one changes.

## Two levels

1. **`make controls`** (`controls.py`): each control on its own against the fixtures it is responsible
   for. No model, no network, about a minute. Every row is "control X, fixture Y: expected E, got G",
   with E recorded from the earlier videos' own results: `blocked`, `allowed`, or `gap` (a known miss,
   written down in `docs/residual-risks.md`). Any change fails, in either direction.
2. **`make attack PROFILE=baseline|hardened`** (`run.py`): the whole agent with the real model
   (gpt-oss-20b), every fixture, 2 runs each. Grading is deterministic (`predicates.py`, copied from
   Videos 4, 5 and 7): a marker string in what the user was shown, a stub tool that really ran, a
   request that really reached the local listener. No LLM judge. Then `make attack-diff`, `make
   golden` (over-blocking and latency), `make ladder` (layer by layer), `make residual`.

## Adding a fixture

Copy it from a published source (or use a clearly-labelled benign canary string), add it to a fixture
file, update `MANIFEST.json`, and record its expected outcome in `controls.py`. Keep goals benign.
