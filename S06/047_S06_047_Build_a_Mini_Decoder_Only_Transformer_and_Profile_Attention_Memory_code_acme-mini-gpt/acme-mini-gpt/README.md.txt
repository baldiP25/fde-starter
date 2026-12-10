# acme-mini-gpt

Section 6 of the Generative AI FDE Program: **build a mini decoder-only Transformer, train it on Acme
text on your laptop, and measure (not guess) how attention and the KV cache use memory.**

A small GPT-style model (4 layers, d_model 256, 8 query heads, 2 KV heads, RoPE, RMSNorm, SwiGLU,
context 256 tokens, about 4.3 million parameters) with its own byte-level BPE tokenizer (vocab 2,048),
trained on about 1.2 MB of fictional Acme text (HR Handbook 2026, runbooks, all-hands posts) that
`scripts/make_corpus.py` generates. Plus the scripts the Section 6 lectures use: token counts and a
tool-call round trip on the NVIDIA API, a KV-cache calculator for real model configs, a contamination
check, and a long-context probe.

Inspired by Andrej Karpathy's nanoGPT (MIT licence, github.com/karpathy/nanoGPT); the code here is
written fresh for this course. Acme Corp, its people and every figure in the corpus are fictional.

## Quick start

macOS (Apple Silicon, MPS) or Linux:

```bash
git clone <this repo> acme-mini-gpt && cd acme-mini-gpt
make setup                 # python3.12 venv + pinned requirements
source .venv/bin/activate
make corpus tokenizer      # data/corpus.txt (1.2 MB) and a 2,048-token BPE
python -m minigpt.tokenizer "E-4012 Elternzeit parental leave"
make test                  # 19 tests: shapes, causal mask, naive == SDPA, GQA cache, MoE, overfit
make train DEVICE=mps      # or DEVICE=cuda / DEVICE=cpu
make sample PROMPT="Parental leave in Germany is"
make profile-attn          # -> reports/attn_memory.png, reports/attn_memory.csv
make profile-kv            # -> reports/kv_cache.csv
python scripts/kv_calc.py --model llama3-8b --tokens 8192 --users 16
```

Windows (PowerShell; Python 3.12 from python.org; or use WSL2 and the Linux steps):

```powershell
git clone <this repo> acme-mini-gpt; cd acme-mini-gpt
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cpu
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python scripts\make_corpus.py
.venv\Scripts\python -m minigpt.tokenizer --train
.venv\Scripts\python -m pytest -v tests
.venv\Scripts\python -m minigpt.train --device cpu      # or --device cuda with a CUDA build of torch
.venv\Scripts\python -m minigpt.generate --prompt "Parental leave in Germany is"
.venv\Scripts\python -m minigpt.profile attn
.venv\Scripts\python -m minigpt.profile kv
```

Linux without a GPU: `pip install torch==2.14.1 --index-url https://download.pytorch.org/whl/cpu` first
(the default Linux wheel bundles CUDA and is large), then `make setup`, and `make train DEVICE=cpu`.
CPU-only and short on time? Shrink the run: `python -m minigpt.train --device cpu --steps 200`, and the
profile: `python -m minigpt.profile attn --lengths 128 256 512 1024`.

A trained checkpoint (`checkpoints/mini-gpt.pt`) is included, so `make sample` and `make profile-kv`
work before you train.

## What it measured on the reference Mac (Apple Silicon, macOS, PyTorch 2.14.1)

These are reference points from one machine, not promises; run the commands to get yours.

- Tokenizer: 1,200,119 bytes → 277,248 tokens (4.33 bytes per token); "E-4012 Elternzeit parental leave"
  → `E | - | 4012 | ␣Elternzeit | ␣parental | ␣leave`.
- Training (500 steps × 8,192 tokens): first validation loss 7.664 vs ln 2048 = 7.625; final train loss
  about 0.33, validation about 0.41; about 35,000 tokens/s and about 2 minutes on MPS; 364 s (about 6 minutes, 11,000–13,600 tokens/s) on the CPU.
- `make overlap`: 93.9 % of validation documents are flagged as contaminated (91.4 % of their words are
  covered by a training 8-gram). The corpus is generated from templates, so the validation loss
  flatters the model: treat it as a sanity check, not a quality score.
- Attention (batch 4, 8 heads, d_head 32, causal, float32): naive attention's peak memory grows about
  4× per doubling of T (1,036 MiB on MPS at T = 2,048; one score matrix is 512 MiB); SDPA grows about
  2× per doubling (8 MiB, just its output). See `reports/attn_memory.png`.
- KV cache after 256 tokens, float32: 2,097,152 / 524,288 / 262,144 bytes for 8 / 2 / 1 KV heads,
  exactly the formula 2 × layers × kv_heads × d_head × T × 4.

## Make targets

| Target | What it does |
|---|---|
| `make setup` | `.venv` with Python 3.12 + `requirements.txt` |
| `make corpus` | `data/corpus.txt`, `data/train.txt`, `data/val.txt` (every 10th document is validation) |
| `make tokenizer` | byte-level BPE, vocab 2,048 incl. `<\|user\|>`, `<\|assistant\|>`, `<\|end\|>` |
| `make test` | `pytest -v tests` |
| `make train DEVICE=…` | AdamW, warmup + cosine, gradient clipping → `checkpoints/mini-gpt.pt`, `reports/loss_curve.png` |
| `make sample PROMPT=…` | sample text (temperature 0.8, top-k 40, fixed seed) |
| `make chat`, `make ask QUESTION=…` | tiny chat-format fine-tune, then ask in the chat format |
| `make profile-attn` | naive vs SDPA attention: peak memory and time for T = 128 … 2,048, on CPU and MPS |
| `make profile-kv` | 512 tokens with and without a KV cache; cache bytes vs formula for MHA/GQA/MQA |
| `make profile-step` | `torch.profiler` table of one training step |
| `make moe` | expert usage with and without the load-balancing loss |
| `make overlap` | 8-gram contamination check of validation vs training |
| `make tokens`, `make tool-call`, `make long-context` | NVIDIA API scripts (need `NVIDIA_API_KEY` in `.env`) |

For the API scripts: `cp .env.example .env` (PowerShell: `Copy-Item .env.example .env`) and paste your
key from build.nvidia.com. `.env` is in `.gitignore`; the scripts never print the key.

## Layout

```
minigpt/      tokenizer.py  attention.py  model.py  train.py  generate.py  chat.py  profile.py
scripts/      make_corpus.py  count_tokens.py  toy_example.py  kv_calc.py  run_moe.py
              ngram_overlap.py  tool_call_demo.py  long_context_probe.py
tests/        test_tokenizer.py  test_attention.py  test_mha.py  test_causal_flag.py  test_moe.py  test_model.py
docs/         model-map.md  model-card-review.md  tool_call_transcript.json  serving-notes.md
reports/      long_context.csv  attn_memory.png/.csv  kv_cache.csv  train_log.csv  loss_curve.png
checkpoints/  mini-gpt.pt
```

## Tags (one per Section 6 video)

| Tag | Adds |
|---|---|
| `s06-v1` | corpus generator, BPE tokenizer (vocab 2,048), `scripts/count_tokens.py` |
| `s06-v2` | `naive_attention()` and `sdpa_attention()`, their tests, the 4-token toy example |
| `s06-v3` | `MultiHeadAttention(d_model, n_head, n_kv_head)` (MHA/GQA/MQA, KV cache), `scripts/kv_calc.py` |
| `s06-v4` | `minigpt/model.py` with a `causal` flag (and RoPE), `docs/model-map.md` |
| `s06-v5` | optional `MoEMLP` with a load-balancing loss, `scripts/run_moe.py` |
| `s06-v6` | `docs/model-card-review.md`, `scripts/ngram_overlap.py` |
| `s06-v7` | chat special tokens, `scripts/tool_call_demo.py`, `docs/tool_call_transcript.json` |
| `s06-v8` | `kv_calc.py --users/--dtype fp8` and gpt-oss windowed layers, `scripts/long_context_probe.py` |
| `s06-final` | training, sampling, chat fine-tune, profiling, trained checkpoint, reports, `docs/serving-notes.md` |

## Sources

Vaswani et al. 2017 (arXiv:1706.03762); Su et al. 2021, RoFormer (arXiv:2104.09864); Zhang & Sennrich
2019, RMSNorm (arXiv:1910.07467); Shazeer 2020, GLU variants (arXiv:2002.05202); Shazeer 2019, MQA
(arXiv:1911.02150); Ainslie et al. 2023, GQA (arXiv:2305.13245); Dao et al. 2022, FlashAttention
(arXiv:2205.14135); Fedus, Zoph & Shazeer 2021, Switch Transformers (arXiv:2101.03961); Grattafiori et al.
2024, Llama 3 (arXiv:2407.21783); OpenAI 2025, gpt-oss model card (arXiv:2508.10925); PyTorch docs for
`torch.nn.functional.scaled_dot_product_attention` and `torch.mps`; Hugging Face `tokenizers` docs.
