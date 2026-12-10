# Lab: numerics and debugging bridge (Section 5, Video 2b, optional)

You build `numdbg`, a small NumPy-only package with four diagnostics a working AI engineer reaches for when numbers look wrong:

| Part | You implement (TODOs) | The failure it catches |
|---|---|---|
| 1. Stable softmax (`stable.py`) | 1 `logsumexp` · 2 `stable_softmax` · 3 `log_softmax` · 4 `cross_entropy_from_logits` | overflow/underflow to NaN or inf; all-masked rows |
| 2. Gradient check (`gradcheck.py`) | 5 `numerical_grad` · 6 `rel_error` · 7 `grad_check` | a planted backward bug that an old-style checker passes |
| 3. Leak detector (`leakage.py`) | 8 `group_split` · 9-10 `Standardizer.fit/transform` · 11 `leak_report` · 12 `evaluate` | near-duplicate rows across splits; statistics fitted on test rows |
| 4. Is it real? (`variance.py`) | 13 `bootstrap_ci` · 14 `paired_bootstrap_diff` · 15 `seed_variance` | a "+1 point" that is one lucky seed |

Given (do not edit): `data.py` (synthetic data), `model.py` (softmax regression with a correct and a planted-bug backward pass),
`leakage.nn1_predict / nearest_train_distance / random_split`, `variance.verdict`, `cli.py`.

Offline, NumPy only, synthetic seeded data. A full test run takes about a second. Estimated learner time: 1 to 1.5 hours.

## Setup (pinned: these exact versions were installed and used for PROOF.md)

`requirements.txt`: numpy==2.3.4, pytest==9.2.0 (+ its dependencies iniconfig==2.3.1, packaging==26.3, pluggy==1.7.0, Pygments==2.21.0). Python 3.12.

macOS / Linux:
```bash
cd lab
python3.12 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
```
Windows PowerShell (written, not run on Windows):
```powershell
cd lab
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

## Run
```bash
python -m pytest -q                              # grades starter/ (the default): your work
LAB_TARGET=solution python -m pytest -q          # the reference
LAB_TARGET=/abs/path/to/your/copy python -m pytest -q
PYTHONPATH=starter python -m numdbg softmax      # also: gradcheck, sweep, leak, variance
```
PowerShell: `$env:LAB_TARGET="starter"; python -m pytest -q` and `$env:PYTHONPATH="starter"; python -m numdbg softmax`.

The tests import `numdbg` ONLY from the workspace named by `LAB_TARGET` (default `starter`); `tests/conftest.py` stops the
session if the import resolves anywhere else, so a starter run never silently grades `solution/`. An unknown target stops with a UsageError.

Expected: starter 62 failed, 5 passed, 5 errors (the 5 passing tests check the given code and fixture); solution 72 passed.
`pytest.ini` turns NumPy `RuntimeWarning`s (overflow, invalid value) into errors: a stable function must not warn.

## Workspaces
| Folder | What |
|---|---|
| `starter/` | your workspace: 15 TODOs, `raise NotImplementedError("TODO n: …")` |
| `solution/` | reference implementation |
| `broken/` | no max shift in `logsumexp` / `stable_softmax` (15 tests fail) |
| `broken-gradcheck/` | one-sided difference + absolute error, h = tol = 1e-4 (7 fail) |
| `broken-leak/` | scaler fitted on all rows before the split (2 fail: only the pipeline tests) |
| `broken-variance/` | bootstrap draws without replacement, so every interval has zero width (5 fail) |
| `fixtures/` | `router_features.npz`: 1,966 synthetic rows, 120 templates, 16 features, 4 teams; `make_fixture.py` regenerates it |
| `tools/` | maintainer scripts: `make_starter.py`, `make_broken.py` (regenerate starter and broken from solution) |

## Debugging hints
- **NaN in softmax**: print `x.max(axis, keepdims=True)`; is the shift broadcasting along the right axis? `keepdims=True` matters for 2-D input.
- **all-masked row gives NaN**: `-inf - (-inf)` is NaN. Replace a non-finite max by 0 before subtracting; `log(0) = -inf` is then the right answer (wrap it in `np.errstate(divide="ignore")`).
- **float32 test fails on dtype**: do not let a Python float or float64 constant upcast your result; build the shift with `.astype(x.dtype)`.
- **gradient check fails on correct code**: are you restoring `x[i]` after each nudge? Are you dividing by `2h` (central), not `h`? Are you in float64?
- **relative error explodes near zero**: you need the `floor` in the denominator.
- **group split leaks**: shuffle the UNIQUE groups, then take whole groups; never shuffle rows.
- **bootstrap interval of width 0**: you sampled without replacement (a permutation has the same accuracy every time).
- **paired bootstrap too wide**: you drew different rows for A and B.

## Expected artifacts
A green `LAB_TARGET=starter python -m pytest -q` (72 passed), and the five CLI commands printing the same numbers as the video
(`python -m numdbg softmax|gradcheck|sweep|leak|variance` with `PYTHONPATH=starter`). Then `TRANSFER.md`. Grading: `RUBRIC.md`.

## Facts verified (URL, date checked)
| Fact used in the lab and video | Source | Checked |
|---|---|---|
| `finfo` exposes `eps`, `max`, `tiny`; float32 max ≈ 3.4028235e38, eps ≈ 1.19e-7; float64 max ≈ 1.797e308, eps ≈ 2.22e-16; exp overflows above ln(max) = 88.72 (float32) / 709.78 (float64) | https://numpy.org/doc/stable/reference/generated/numpy.finfo.html (v2.5 docs); values MEASURED with `np.finfo` on NumPy 2.3.4 | 2026-11-04 |
| `scipy.special.logsumexp(a, axis=None, b=None, keepdims=False, return_sign=False)` computes log Σ exp "in a numerically more stable way" | https://docs.scipy.org/doc/scipy/reference/generated/scipy.special.logsumexp.html (v1.18.0 docs) | 2026-11-04 |
| SciPy's logsumexp returns -inf for [-inf, -inf], 0 for [0, -inf], inf for [inf, 1] (the docs page does not state it) | MEASURED on SciPy 1.18.1 in a scratch venv (SciPy is not a lab dependency) | 2026-11-04 |
| Centred difference error O(h²) vs one-sided O(h); use relative error; ≤ 1e-7 satisfied, > 1e-2 probably wrong, 1e-4 too high for smooth functions; single precision can show ~1e-2 on a correct gradient; smaller h is not always better | https://cs231n.github.io/neural-networks-3/ ("Gradient checks") | 2026-11-04 |
| Percentile bootstrap interval | B. Efron, R. J. Tibshirani, *An Introduction to the Bootstrap*, Chapman & Hall/CRC, 1993 (book; not fetched) | — |
| `np.random.default_rng(seed)` Generator: `integers`, `permutation`, `choice` | NumPy Generator API (behaviour exercised by the tests on NumPy 2.3.4) | 2026-11-04 |

## Safety
Synthetic data only; no network, keys, accounts or real people. Nothing here calls a provider. There is no optional live part.
