# acme-triage-ft

Fine-tune a small open model to triage Acme help-desk tickets, and compare it, on the same eval,
with prompting, RAG, and a large hosted model. Capstone for the course series
"Fine-Tuning, Model Adaptation and Post-Training" (Video 8).

Every ticket gets one JSON envelope:

```json
{"category": "network", "priority": "P2", "team": "IT-Network",
 "reply": "Please reinstall the Acme VPN client 6.2 from Self-Service (NET-VPN-03).",
 "policy_refs": ["NET-VPN-03"]}
```

Format, labels and house style are **behaviour** (a fine-tuning candidate). Policy facts such as
"Germany: 16 weeks of parental leave (HR-HB-14)" are **knowledge** (a RAG candidate). The eval
measures both, plus a small general-ability slice to catch regressions.

| piece | what |
|---|---|
| base model | `Qwen/Qwen2.5-1.5B-Instruct` (Apache-2.0; check the current licence on the model card) |
| teacher + hosted reference | `openai/gpt-oss-20b` on the NVIDIA API |
| retrieval | `nvidia/llama-nemotron-embed-vl-1b-v2` (NVIDIA API) over `policies/*.md` |
| training (macOS) | MLX-LM LoRA, `train/lora_config.yaml` |
| training (Linux/Windows + NVIDIA GPU) | Hugging Face TRL + PEFT, `train/train_hf.py` (same data, same LoRA settings) |
| serving | FastAPI + a web page (`serve/`), or `mlx_lm.server` (OpenAI-compatible) |

Everything about Acme is fictional. Tickets are synthetic (see `data/generated/DATA_CARD.md` after `make data`).

## Quick start (macOS, Apple silicon)

Needs Python 3.12, about 10 GB of free disk and 16 GB of memory (24 GB is comfortable), and an NVIDIA API key
(build.nvidia.com).

```bash
git clone <this repo> acme-triage-ft && cd acme-triage-ft
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env            # then put your NVIDIA_API_KEY in .env
make check                      # key (masked), hosted models answer, MLX sees the GPU
make model                      # downloads the base model (~3 GB) into ~/.cache/huggingface
make data                       # synthetic tickets -> validate -> dedup -> split   (~5-10 min, API)
make baselines                  # prompt-only, few-shot, few-shot + RAG, hosted reference
make train                      # LoRA SFT with MLX-LM (~10 min on a 24 GB M-series Mac)
make eval                       # fine-tuned and fine-tuned + RAG, then the scorecard + chart
make fuse                       # merge the adapter into the weights, check it answers the same
make serve                      # http://127.0.0.1:8000  (second terminal: make anchors)
make test
```

Results land in `eval/results/*.json`, `reports/scorecard.md`, `reports/scorecard.png` and
`reports/loss_curve.png`. Your numbers will differ a little: the synthetic data is regenerated
by `make data`, and hosted models change.

## Linux or Windows with an NVIDIA GPU (TRL + PEFT)

MLX runs only on Apple silicon. Everything except training and local inference is the same.

```bash
python3.12 -m venv .venv && source .venv/bin/activate        # Windows: see below
pip install torch --index-url https://download.pytorch.org/whl/cu128   # pick your CUDA build at pytorch.org
pip install -r requirements-hf.txt
cp .env.example .env                                           # add NVIDIA_API_KEY
python -m scripts.check_env                                    # the MLX line FAILs here; that's expected
python -m data.build_dataset
python -m train.train_hf --merge                               # adapters/acme-triage-lora-hf, models/acme-triage-fused-hf
```

`train_hf.py` uses the same `data/sft/*.jsonl`, r=16, alpha=32, dropout 0.05, all linear layers,
lr 2e-4 cosine, 2 epochs, loss on the assistant turn only. It was smoke-tested for 3 steps, not used
for the results in this repo. Serve the merged model with vLLM (`vllm serve models/acme-triage-fused-hf`)
or transformers. `eval/run_eval.py` and `serve/app.py` use MLX for the local model, so on Linux point
them at a vLLM endpoint instead (an OpenAI-compatible client is a few lines; see `Hosted` in `eval/run_eval.py`).
Unsloth works too and is faster on a single GPU; keep the same LoRA settings.

**CPU only**: training a 1.5B model on CPU takes hours; set `BASE_MODEL=Qwen/Qwen2.5-0.5B-Instruct`
in `.env` and expect slower, weaker results. Inference on CPU is fine for a demo.

**WSL2**: install the NVIDIA driver on Windows (not inside WSL), then CUDA-enabled torch inside WSL
Ubuntu; keep the repo inside the WSL filesystem (`~/`), not under `/mnt/c`, or file I/O is slow.

### Windows PowerShell (no make)

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements-hf.txt
Copy-Item .env.example .env          # then edit .env
python -m scripts.check_env
python -m data.build_dataset
python -m train.train_hf --merge
python -m pytest -q
```

## The configurations in the scorecard

| name | model | prompt | RAG |
|---|---|---|---|
| prompt-0shot | base | full instructions + policy catalogue | no |
| prompt-4shot | base | full + 4 examples | no |
| rag-4shot | base | full + 4 examples | top-3 policy sections |
| ft | base + LoRA | one sentence | no |
| ft-rag | base + LoRA | one sentence | top-3 policy sections |
| hosted | gpt-oss-20b | full + 4 examples | top-3 policy sections |

Metrics: valid envelope (JSON + schema), category / priority / team accuracy and policy-reference
correctness on 90-ish held-out tickets (September tickets of seen types + 8 held-out ticket types),
policy-fact accuracy on 18 policy questions, a 16-question general-ability slice (no triage prompt),
median latency of single requests, prompt tokens per ticket.

## Layout

```
data/seeds.yaml          40 hand-written ticket templates (labels by a person)
data/build_dataset.py    generate -> validate -> dedup -> split -> data/sft + data card
policies/*.md            18 Acme policies (the RAG corpus)
triage/                  schema + validator, prompts, retrieval, NVIDIA client, MLX wrapper
train/lora_config.yaml   MLX-LM LoRA config;  train/run_mlx.py runs it and plots the loss
train/train_hf.py        the same with TRL + PEFT (NVIDIA GPU)
eval/                    test sets, run_eval.py, report.py
serve/                   FastAPI + web page
tests/                   parser/validator tests, dataset leakage tests
```

## Troubleshooting

| symptom | fix |
|---|---|
| `No Metal device available` | MLX needs Apple silicon and a normal (non-sandboxed, non-VM) session |
| `NVIDIA_API_KEY is not set` | `cp .env.example .env` and paste the key |
| 429 / timeouts during `make data` | the client retries; re-run, finished templates are cached in `data/generated/raw/` |
| pip certificate errors behind a proxy | `pip install --trust-host pypi.org ...` or set `PIP_CERT` to your corporate CA bundle |
| out of memory while training | lower `batch_size` to 2 in `train/lora_config.yaml`, or use a 4-bit model (QLoRA): `BASE_MODEL=mlx-community/Qwen2.5-1.5B-Instruct-4bit` |
| port 8000 busy | `make serve PORT=8001` and `make anchors PORT=8001` |
| model download slow / stalls | re-run `make model` (it resumes); `HF_HUB_DISABLE_XET=1` can help; or set `HF_ENDPOINT` to a mirror |
