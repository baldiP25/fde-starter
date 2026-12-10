# acme-inference-bench

Benchmark and optimise LLM serving for Acme's **agent workload**: every call carries a ~2.4k-token shared prefix (system prompt, policy notes, 14 tool schemas), outputs are short, and one user request fans out into many calls. Section 17 of the Generative AI FDE Program builds this repo one video at a time (tags `s17-v1` … `s17-v8`, hands-on `s17-final`).

Honesty labels used everywhere in this repo:

- **Hosted** numbers come from the shared hosted NVIDIA API endpoint (`https://integrate.api.nvidia.com/v1`): they include the network and a shared GPU pool, vary by time of day, and are **not a hardware benchmark**.
- **Local** numbers come from one laptop (the course used an Apple M5 MacBook Pro, 24 GB, Metal) running a small model (Qwen2.5-1.5B-Instruct). The laptop was shared with other jobs, so the reports show medians and ranges.
- **Reference / theory**: anything that needs NVIDIA GPUs (vLLM, SGLang, TensorRT-LLM, NIM containers, Dynamo, multi-GPU sizing) is shown as reference and was **not executed** in the course.
- Acme, its people and its data are fictional.

## Quick start

macOS / Linux (Python 3.12):

```bash
git clone <this repo> acme-inference-bench && cd acme-inference-bench
make setup                      # .venv + pinned requirements
cp .env.example .env            # put your NVIDIA_API_KEY in .env (never commit it)
make test                       # offline unit tests
make bench-hosted CONC=1 N=1    # one real request to the hosted endpoint
```

Windows (PowerShell, Python 3.12; `make` is optional):

```powershell
git clone <this repo> acme-inference-bench; cd acme-inference-bench
py -3.12 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env     # then edit .env
Get-Content .env | ForEach-Object { if ($_ -match '^([A-Z_]+)=(.*)$') { Set-Item "env:$($matches[1])" $matches[2] } }
.venv\Scripts\python -m pytest
.venv\Scripts\python -m bench.run --target hosted --workload agent --conc 1 --n 1
```

## Metrics (Video 1)

Client-side timing (`bench/client.py` streams every response; `bench/metrics.py` computes), with the NVIDIA GenAI-Perf / AIPerf definitions:

- **TTFT** = first generated token − request sent (queueing + prefill + first step + network). Reasoning models also get **TTFO**, the first *answer* token.
- **ITL** (TPOT) = (E2E − TTFT) ÷ (output tokens − 1), output tokens from the server's `usage`.
- **E2E** = last token − request sent. Throughput = output tokens ÷ benchmark duration (first send → last response).
- **Goodput** = requests that meet *every* SLO in `slo.yaml` ÷ duration (DistServe, Zhong et al. 2024, arXiv:2401.09670). Failed requests and HTTP 429s are counted, never hidden.

Client-side numbers include everything between your code and the model. Cross-check with an independent tool: NVIDIA AIPerf (`pip install aiperf`; `aiperf profile --model <m> --url <base> --endpoint-type chat --streaming --concurrency 8 --request-count 64 --goodput "time_to_first_token:1000 inter_token_latency:50"`) or `vllm bench serve --goodput ttft:1000 tpot:50`. Neither was run in the course.

```bash
make bench TARGET=hosted WORKLOAD=agent CONC=1,2,4,8 N=8     # closed-loop sweep -> results/*.json
make summarize                                                # one table for all result files
```

`results/s17-v1_hosted_single.json` is one real request to the hosted endpoint, committed as an example of the raw format.

## KV cache and prefix caching (Video 2)

```bash
python -m calc.kv --config calc/configs/Qwen2.5-1.5B-Instruct.config.json --prefix 2400 --calls 32 --budget-gib 4
```

Per token = 2 × layers × KV heads × head_dim × bytes (Qwen2.5-1.5B: 2 × 28 × 2 × 128 × 2 = 28,672 B). `--bytes 1` for an FP8 cache.

`bench/prefix_cache.py` sends the same Acme agent prompt in two layouts (stable text first vs a timestamp and request id first) and reports TTFT and the server's `cached_tokens`. Start a local server first:

- macOS: `HF_HUB_OFFLINE=1 .venv/bin/mlx_lm.server --model Qwen/Qwen2.5-1.5B-Instruct --port 18911` (MLX-LM keeps prompt caches by default; `--prompt-cache-size N`).
- llama.cpp (any OS): `llama-server -m qwen2.5-1.5b-instruct-q8_0.gguf --port 18911` (per-slot prompt cache, `cache_prompt` true by default; `--cache-reuse N` for KV shifting). Verify the flags against your llama.cpp version.

```bash
make bench-prefix BASE_URL=http://127.0.0.1:18911/v1
```

## Batching knobs (Video 3)

```bash
python -m bench.sweep --base-url http://127.0.0.1:18911/v1 --conc 1,2,4,8,16 --out results/sweep.csv
```

One line per point (`C=…  out … tok/s  TTFT p50 … s  ITL p50 … ms`), `results/sweep.csv` (`label,concurrency,requests,failed,out_tok_s,req_s,ttft_p50,ttft_p95,itl_p50,itl_p95,e2e_p50,goodput`) and `results/sweep.svg` (throughput vs ITL). `--label parallel=8 --append` overlays server settings. Goodput uses the `laptop` SLO in `slo.yaml` (TTFT ≤ 1.5 s, ITL ≤ 100 ms; illustrative).

| Engine | Knobs |
|---|---|
| MLX-LM `mlx_lm.server` | `--decode-concurrency N`, `--prompt-concurrency N` (both 1 = no batching), `--prefill-step-size` (prefill chunk) |
| llama.cpp `llama-server` | `--parallel N` (slots), `--cont-batching` (on by default), `-b/--batch-size`, `-ub/--ubatch-size` |
| vLLM (reference, not run here) | `--max-num-seqs`, `--max-num-batched-tokens`, `--scheduling-policy fcfs\|priority` |

## Quantization, speculative decoding, quality (Video 4)

Apple silicon (MLX-LM):

```bash
make quantize        # models/qwen1.5b-q8, -q4 (+ the triage model if TRIAGE_MODEL is set): mlx_lm.convert -q --q-bits 8|4 --q-group-size 64
make quality         # both evals on bf16 / 8-bit / 4-bit, side by side, with a quality gate
make draft-model     # Qwen2.5-0.5B-Instruct draft (about 1 GB, into models/hf; skips cleanly if downloads are blocked)
make spec            # speculative decoding: acceptance, tokens per target pass, speed-up, every changed output
```

- Weight-only quantization speeds up **decode** (fewer bytes per step), not long-prompt **prefill** (the matmuls still run in 16-bit).
- Always re-run the evals per variant: structured output can break before facts do. `quality/run.py` reports both evals: Section 15's 40 grounded questions (five code graders) and Section 10's 90 held-out triage tickets + 4 anchors (`TRIAGE_MODEL` = the fine-tuned triage model). A variant fails the gate if any metric drops more than 5 points below bf16.
- Speculative greedy outputs can diverge from the target alone at near-ties (the verifier scores several tokens at once through a different kernel shape); `bench/spec.py` reports every divergence instead of assuming identity.

llama.cpp (any OS; not run in the course, llama.cpp was not installed; verify flags against the llama.cpp README):

```bash
python convert_hf_to_gguf.py <hf model dir> --outfile qwen-f16.gguf --outtype f16
llama-quantize qwen-f16.gguf qwen-q8_0.gguf Q8_0
llama-quantize qwen-f16.gguf qwen-q4_k_m.gguf Q4_K_M
llama-bench -m qwen-q4_k_m.gguf -p 512 -n 128
llama-server -m qwen-q8_0.gguf -md qwen0.5b-q8_0.gguf --draft-max 8 --port 18911     # speculative decoding
```

On an NVIDIA GPU (reference, not run): vLLM `--quantization fp8` or a pre-quantized FP8/NVFP4 checkpoint, `--kv-cache-dtype fp8`, and `--speculative-config` (draft model, EAGLE, n-gram); TensorRT-LLM's quantization toolkit (FP8, NVFP4) and its speculative decoding modes.

## Sizing (theory, Video 5)

```bash
make plan            # python -m calc.plan: weights, KV, per-GPU memory for TP/PP/EP, bytes per token, minimum GPUs
python -m calc.plan --config calc/configs/gpt-oss-120b.config.json --precision mxfp4-experts --ctx 16384 --gpu-gb 141
```

Every output is an estimate: confirm by benchmark. Configs (`calc/configs/`) are the public `config.json` files of `meta-llama/Llama-3.1-70B-Instruct` (NVIDIA FP8 variant `nvidia/Llama-3.1-70B-Instruct-FP8`), `openai/gpt-oss-120b`, `deepseek-ai/DeepSeek-V3` and the Qwen2.5 models (Hugging Face).

Requires NVIDIA GPUs — not executed in this course:

- vLLM: `--tensor-parallel-size`, `--pipeline-parallel-size`, `--data-parallel-size`, `--enable-expert-parallel`; e.g. `vllm serve deepseek-ai/DeepSeek-V3-0324 --tensor-parallel-size 1 --data-parallel-size 8 --enable-expert-parallel`.
- TensorRT-LLM: `trtllm-serve <model> --tp_size 8 --pp_size 2 --ep_size …`.

## Serving architecture (Video 6)

`docs/serving-architecture.md`: what Acme runs today (one aggregated pool, prefix caching, chunked prefill, KV-aware routing) and the measured triggers that would make it revisit prefill/decode disaggregation. The KV calculator has a transfer option:

```bash
python -m calc.kv --config calc/configs/Qwen2.5-72B-Instruct.config.json --prefix 12000 --transfer-gbps 50,12.5,400
```

## Serving engines (Video 7)

One app, one OpenAI-compatible interface, one base URL per backend (`targets.yaml`). The adapter fields that differ per backend: model id, chat template, tool-call parser, structured-output mode (`response_format` support), reasoning options (e.g. `reasoning_effort`), token budget.

```bash
make portability-test TARGETS=hosted-nim,local    # same smoke test everywhere: chat, tool call, JSON schema
```

Prints `<target>  tools n/3  json n/3`; where a backend ignores `response_format`, the reply goes through the Section 7 validate-and-repair path (`json 0/3 -> repair 3/3`) instead of failing silently. Targets without a key are skipped.

`deploy/` holds REFERENCE launch files (not run in this course; they need an NVIDIA GPU): `vllm.sh` (port 8000), `sglang.sh` (port 30000, plus the router), `trtllm.sh` (`trtllm-serve`, port 8000), `nim-compose.yaml` (pinned `nvcr.io/nim/...` tag, `NGC_API_KEY` from the environment, readiness `/v1/health/ready`).

Ops checklist: health and readiness routes per engine; Prometheus metrics; autoscale on queue depth or KV-cache usage, not CPU; pin the model revision, engine version, container tag and profile; warm up before taking traffic; MIG vs MPS for sharing a GPU.

## NeMo Agent Toolkit (Video 8)

```bash
make nat-setup      # separate venv .venv-nat: nvidia-nat[langchain]==1.9.0, nvidia-nat-eval, nvidia-nat-profiler, the local plugin
make nat-run        # Lena's question through nat/acme_workflow.yml (tool_calling_agent, hosted openai/gpt-oss-20b)
make nat-eval       # nat eval --config_file nat/acme_eval.yml -> results/nat_eval, then a summary
make check          # key masked, every hosted model in targets.yaml pinged ("pin model names, test them")
```

Python 3.11–3.13 (PyPI). Windows: `py -3.12 -m venv .venv-nat`, then `.venv-nat\Scripts\python -m pip install "nvidia-nat[langchain]==1.9.0" nvidia-nat-eval==1.9.0 nvidia-nat-profiler==1.9.0 -e nat\acme_nat_tools` and `.venv-nat\Scripts\nat run --config_file nat\acme_workflow.yml --input "…"` (the Windows steps were not tested in the course). The hosted endpoint needs `NVIDIA_API_KEY`; results vary with the shared endpoint. `docs/platform-map.md` maps each NVIDIA component to our alternative and the measurement that would trigger adopting it.

## Hands-on: benchmark and optimise (Video 9)

The whole run, in order (macOS on Apple silicon; about 45 minutes, mostly model runs):

```bash
make tree && make setup && cp .env.example .env    # key (and optionally TRIAGE_MODEL) into .env
make check                                         # key masked, hosted models answer, MLX sees the GPU, models found
make workload                                      # workloads/agent.jsonl (200 calls) + rag.jsonl, token statistics
make calc                                          # KV per token / per prefix / what fits
make bench-hosted MODEL=openai/gpt-oss-20b CONC=1,2,4,8 N=8
make bench-hosted MODEL=nvidia/nemotron-3-super-120b-a12b CONC=1,4 N=4
make bench-hosted MODEL=nvidia/nemotron-3-super-120b-a12b CONC=1,4 N=4 MAX_TOKENS=1024   # a reasoning model needs room to answer
make quantize && make speed                        # 8-bit and 4-bit; decode tok/s and agent TTFT, medians and ranges
make serve-local QUANT=q8 PARALLEL=4               # in a second terminal
make bench-prefix                                  # stable-first vs variable-first: TTFT and cached tokens
make sweep PARALLEL=1,8 CONC=1,4,8 QUANT=q8        # starts a server per setting; goodput under slo.yaml
make draft-model && make spec                      # speculative decoding at batch 1
make quality                                       # is the faster model still right?
make report                                        # reports/bench.md + reports/bench.html (charts, chosen config)
make portability-test                              # the same smoke test on hosted + local
make test
```

`reports/bench.md` from the course run is committed as an example; yours will differ (hardware, load, time of day).

Per-OS tips:

- **Linux / Windows with an NVIDIA GPU**: build llama.cpp with CUDA (`cmake -B build -DGGML_CUDA=ON`) or use vLLM; every `bench/` tool takes `--base-url`, so `make bench-prefix`, `make sweep` (with `BASE_URL`/`LABEL`) and `make portability-test` work unchanged against `llama-server` or `vllm serve`.
- **CPU-only machines**: expect far lower tokens/s; use a Q4_K_M GGUF and `--parallel 2`.
- **Windows**: Defender may slow the first model load; run the `python -m …` commands from the Makefile in PowerShell. `make quantize`, `speed`, `spec` and `quality` use MLX-LM (Apple silicon only); on other systems use the llama.cpp commands above.
- Hugging Face downloads (`make model`, `make draft-model`) can be blocked by proxies; the draft step skips cleanly.

### On an NVIDIA GPU (not executed in the course)

Serve the same model with `deploy/vllm.sh` (or a NIM container, `deploy/nim-compose.yaml`), point `targets.yaml` at it, and re-run the same commands: `python -m bench.run --target <name> --workload-file workloads/agent.jsonl --conc 1,4,16,64`, `python -m bench.prefix_cache --base-url http://<gpu-host>:8000/v1`, `python -m bench.sweep --base-url …`, `make portability-test TARGETS=<name>`. Size the GPUs with `make plan`, and scale out (Dynamo KV-aware routing, then disaggregation only if the triggers in `docs/serving-architecture.md` fire).

## Layout

`bench/` client, metrics and benchmarks · `calc/` calculators · `workloads/` request sets · `slo.yaml` illustrative SLOs · `local/` local model variants · `quality/` evals · `docs/` · `deploy/` reference launch files · `targets.yaml` · `nat/` NeMo Agent Toolkit · `tests/` offline unit tests (`make test`; live checks: `pytest -m live`).

Licences: Qwen2.5 models are Apache-2.0. All Acme data is fictional.
Data in `quality/data/` comes from earlier course repos: Section 15's grounded cases (`s15-2` graders) and Section 10's held-out triage tickets and anchors (`acme-triage-ft`).
`workloads/data/s11_tasks.jsonl` holds the 24 user tasks of Section 11's bench (`acme-agent-patterns`, `bench/tasks.jsonl`).
