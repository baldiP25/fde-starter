# acme-router-nn

A small PyTorch network that reads an Acme employee's message and routes it to `hr`, `it`,
`payments-oncall` or `finance`. It is the lab rat of Section 5 of the Generative AI FDE Program
(machine learning and deep learning foundations): small enough to train in seconds on a laptop
CPU or Apple-Silicon GPU, big enough to make every classic training bug.

- Lena: "How many weeks of parental leave do I get in Germany?" → `hr`
- Priya: "E-4012 spiking on checkout again" → `payments-oncall`
- Bob: "Q3 operating margin by region?" → `finance`
- Alice: "VPN drops every morning" → `it`

The data is **synthetic** (Acme is fictional): `data/make_tickets.py` writes ~4,000 messages
from 79 sentence templates, with `template_id`, `created_at` and a leaky `assigned_team` column.
The model is `RouterMLP`: hashed word uni+bigrams (4,096 buckets) → 64 hidden units → 4 logits.
See `docs/MODEL_CARD.md` for data, splits, metrics and limitations.

## Quick start

macOS / Linux (Python 3.12):

```bash
git clone <repo-url> acme-router-nn && cd acme-router-nn
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -c "import torch; print(torch.__version__, torch.backends.mps.is_available())"
make data           # tickets, splits, leakage report
make train          # DEVICE=auto picks mps -> cuda -> cpu; best model -> models/router.pt
make eval           # test split: per-class precision/recall, confusion matrix
make predict TEXT="E-4012 spiking on checkout again"
make test
```

- **macOS (Apple Silicon)**: the PyPI wheel includes the MPS backend; `make train DEVICE=mps` or `DEVICE=cpu`.
- **Linux**: CPU works everywhere. With an NVIDIA GPU, first install torch from the selector on
  pytorch.org (`pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cu1xx`), then
  `pip install -r requirements.txt`, and `make train DEVICE=cuda`. FP16 autocast needs the GradScaler
  (`--amp fp16` turns it on); BF16 needs Ampere or newer.
- **Windows (PowerShell)**: no `make`; run the modules directly:

```powershell
git clone <repo-url> acme-router-nn; cd acme-router-nn
py -3.12 -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python data\make_tickets.py; python -m acme_router.data
python -m acme_router.train --device cpu      # or --device cuda
python -m acme_router.eval
python -m acme_router.predict "VPN drops every morning"
python -m acme_router.debug --device cpu
python -m pytest -q
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5050
```

  DataLoader workers use `spawn` on Windows and macOS: `--workers 2` works because every entry point
  is guarded by `if __name__ == "__main__":` and `acme_router/data.py` imports without side effects.

## Make targets

| target | what it does |
|---|---|
| `make data` | `data/make_tickets.py` → `data/tickets.csv`; splits (random / group / time) → `data/splits.json`; leakage report → `reports/leakage.txt` |
| `make one-step` | one forward + backward pass: shapes, initial loss vs ln(4), gradient norm per layer |
| `make train` | train (`DEVICE=auto\|cpu\|mps\|cuda`, extra flags in `ARGS=`); best-val model → `models/router.pt`; curves → `reports/train_curve.png`; logged to MLflow |
| `make eval` | the test split, once: accuracy, macro-F1, per-class precision/recall, confusion matrix (`reports/confusion_matrix.png`) |
| `make predict TEXT=...` | `route(text) -> (label, probability)` |
| `make debug` | the debugging checklist (below) with `train.py`'s defaults |
| `make overfit-batch` | checklist step 3 alone: one batch, 200 steps, loss → ~0 |
| `make lr-find` | LR range test → `reports/lr_find.png` |
| `make sweep-act` | relu / gelu / tanh / sigmoid × depth 2 / 8 × 3 seeds → `reports/activations.csv` |
| `make amp` / `make accum` | bf16 and fp16 autocast runs; batch 64 vs 16 × 4 accumulation |
| `make track` | MLflow UI on http://127.0.0.1:5050 |
| `make test` | pytest: leakage, shapes, initial loss, gradcheck, accumulation, overfit-one-batch, eval mode, resume |
| `make paraphrase` | optional: refresh the cached NVIDIA API paraphrases (needs a key; see below) |

Training flags (`python -m acme_router.train --help`): `--split {random,group,time}` (default group),
`--activation {relu,gelu,tanh,sigmoid}`, `--depth`, `--init {default,he}`, `--dropout` (0.1),
`--norm {none,layernorm}` (layernorm), `--optimizer {sgd,momentum,adam,adamw}` (adamw), `--lr` (1e-3),
`--weight-decay`, `--clip` (1.0), `--label-smoothing`, `--patience` (5, early stopping on val macro-F1),
`--schedule {constant,warmup_cosine}`, `--warmup-ratio` (0.05), `--batch-size`, `--accum`,
`--amp {off,bf16,fp16}`, `--sampler {shuffle,weighted}`, `--workers`, `--seed`, `--save`/`--resume`
(full checkpoint), `--stop-after`, `--[no-]augment`, `--[no-]track`.

## The debugging checklist (`make debug`)

Adapted from Andrej Karpathy, "A Recipe for Training Neural Networks" (2019). Each check runs
through `train.py`'s own functions, with its default settings:

1. **Look at the data**: class counts and a few training rows.
2. **Initial loss ≈ ln(C)**: 1.386 for four classes, from an untrained model.
3. **Overfit one batch**: 32 messages, 200 steps, no dropout: the loss must reach ~0.
4. **Train/eval modes and splits**: evaluating twice gives the same number (dropout off in eval);
   no template or message shared between train and test.
5. **Gradients and curves**: the same batch at learning rate 0 must give the same gradient norm every
   step (no accumulation); the LR range test's steepest drop should be near the configured LR.
6. **Change one thing at a time**, then run the checklist again.

The `bugs` branch has five planted bugs, one commit each (`git log --oneline s05-final..bugs`).
Find them with the checklist before you read the diffs.

## Experiment tracking

Every `make train` run is logged to MLflow (`sqlite:///mlflow.db`; MLflow 3 no longer accepts the old
`./mlruns` folder store by default): parameters (+ `effective_batch`), tags `git_sha`, `data_hash`,
`torch`, `python`, `machine`, `device`, per-step `train_loss`, per-epoch `val_acc` / `val_macro_f1` /
`grad_norm`, and `confusion_matrix.json`. Run names look like `router-bf16-b64x1-s0`.
`make track` serves the UI on port 5050. Notes: on CPU, autocast can be slower than fp32; on MPS,
bf16 and fp16 autocast run with PyTorch 2.14; on CUDA, fp16 needs the GradScaler, bf16 does not.

## Data augmentation with cached NVIDIA API paraphrases

`data/paraphrases.jsonl` holds 4 paraphrases each of 2 messages per template, written once by
`openai/gpt-oss-20b` on the NVIDIA API (`data/paraphrase_nvidia.py`). The cache is committed, so every
run trains on exactly the same data and no key is needed. Training adds only paraphrases of
**training** templates (`--augment`, on by default; `--no-augment` to compare). To refresh it:

```bash
cp .env.example .env    # put your key in .env (never commit it)
set -a; . ./.env; set +a
make paraphrase         # skips templates that are already cached
```

## Tags

| tag | adds |
|---|---|
| `s05-v1` | `data/make_tickets.py`, `acme_router/data.py` (`split` random/group/time, leakage report), `make data`, no-leakage test |
| `s05-v2` | hashed n-gram features (`features.py`), `RouterMLP` (`model.py`), `scripts/one_step.py`, initial-loss + gradcheck tests |
| `s05-v3` | `--activation`, `--depth`, `--init he`, a first `train.py`, `make sweep-act` |
| `s05-v4` | `optim.py` (parameter groups, `build_optimizer`), `--optimizer`/`--lr`, gradient clipping, `lr_find.py`, `make lr-find` |
| `s05-v5` | dropout, LayerNorm, label smoothing, early stopping, warmup+cosine; best model → `models/router.pt`; cached NVIDIA paraphrases |
| `s05-v6` | Dataset/DataLoader, `pick_device`, seeds, full checkpoint `--save`/`--resume`, `--stop-after`, weighted sampler |
| `s05-v7` | `--amp`, `--accum`, MLflow tracking, `make track`/`amp`/`accum`, accumulation test |
| `s05-final` | eval, `route()`, the debugging checklist, more tests, the trained router and its model card |

Branch `bugs` = `s05-final` + five planted bugs.

## Layout

```
data/make_tickets.py        synthetic messages (deterministic)
data/paraphrase_nvidia.py   optional: refresh the paraphrase cache
data/paraphrases.jsonl      cached NVIDIA API paraphrases (committed)
acme_router/features.py     crc32-hashed uni+bigrams -> [batch, 4096]
acme_router/data.py         tickets, split(), leakage report, TicketDataset
acme_router/model.py        RouterMLP
acme_router/optim.py        parameter groups, optimisers, LR schedules
acme_router/train.py        training loop, checkpoints, AMP, accumulation, MLflow
acme_router/eval.py         test-split report
acme_router/predict.py      route(text) -> (label, prob)
acme_router/debug.py        the checklist
acme_router/lr_find.py      LR range test
acme_router/sweep.py        activation sweep
scripts/one_step.py         one forward/backward pass
tests/                      pytest
models/router.pt            the trained router (1 MB)
docs/MODEL_CARD.md
```
