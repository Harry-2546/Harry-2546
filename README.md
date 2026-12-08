### Hi, I'm Jinghan Zhang 👋

CS at Northeastern (graduating May 2027). I run open-weight LLMs on my own Blackwell GPUs (13 self-owned RTX 5090s), use them every day through a self-hosted agent, and send upstream the fixes I find along the way.

- 🔧 **LLM inference:** vLLM + FlashInfer on consumer Blackwell (SM120). I work on single-stream decode latency, NVFP4 / MXFP8 kernels, speculative decoding (MTP), and PCIe tensor parallelism.
- 🤖 **Agents:** a [Hermes Agent](https://github.com/NousResearch/hermes-agent) stack on my own vLLM backend, with all-local RAG memory and no cloud API.
- 🛡️ **Safety eval:** I fine-tuned and evaluated Llama Guard 3 at Inflection AI and in coursework.

#### Upstream work

| PR | What it does | Status |
|---|---|---|
| [flashinfer#10148](https://github.com/flashinfer-ai/flashinfer/pull/10148) | Runs b12x W4A16 NVFP4 MoE unpadded with tile_k=32: MoE call −22% / −24%, decode +5.1% (8-way +8.1%), 4 GB freed per GPU | approved |
| [flashinfer#10147](https://github.com/flashinfer-ai/flashinfer/pull/10147) | Fixes a b12x smem swizzle bug that silently corrupted prefill, with a regression test that fails on main | in review |
| [vllm#70709](https://github.com/vllm-project/vllm/pull/70709) | Adds `speculative_config.linear_backend` so the MTP drafter can pick its own GEMM backend. This fixes an FP8 draft-head startup failure on SM120 ([#70671](https://github.com/vllm-project/vllm/issues/70671)) | open |
| [vllm#70703](https://github.com/vllm-project/vllm/pull/70703) | Restores FlashInfer's CP route for GDN prefill: cold 60K TTFT −3.3% | open |
| [vllm#70698](https://github.com/vllm-project/vllm/pull/70698) | Allows expandable segments with CPU KV offload. 0 OOM since the fix, 33,000+ requests | open |
| [vllm#70616](https://github.com/vllm-project/vllm/pull/70616) · [#70613](https://github.com/vllm-project/vllm/pull/70613) · [#70617](https://github.com/vllm-project/vllm/pull/70617) | Small fixes: linear-backend fallback per layer, layer name in the NVFP4 alignment error, warning for `hf_overrides` keys that miss `text_config` | open |
| [hermes-agent#159481](https://github.com/NousResearch/hermes-agent/pull/159481) · [#163694](https://github.com/NousResearch/hermes-agent/pull/163694) | Adds my [url-date-slash-restore](https://github.com/Harry-2546/hermes-url-date-slash-restore) plugin to the official catalog. It repairs links the LLM corrupts (54 live fixes) | merged |
| [hermes-agent#148670](https://github.com/NousResearch/hermes-agent/pull/148670) | Fixes model-server type detection | open |

I also reproduced a prefix-cache miss that a maintainer could not ([vllm#68779](https://github.com/vllm-project/vllm/issues/68779#issuecomment-7421725264)): 0 → 22,400 cached tokens, TTFT 1.7 → 0.3 s. And I triaged a CUDA-graph illegal-memory-access crash in [vllm#66277](https://github.com/vllm-project/vllm/pull/66277).

#### Projects

- **[qwen3.8-flash-next-rtx5090-vllm](https://github.com/Harry-2546/qwen3.8-flash-next-rtx5090-vllm):** serves Qwen3.8-Flash-Next on 4× RTX 5090 (PCIe, TP4) with 524K context and MTP. Includes a flag-by-flag recipe. Agent request latency −27% (6.00 → 4.39 s), decode +31% vs stock vLLM.
- **[llm-inference-bench](https://github.com/Harry-2546/llm-inference-bench):** reproducible multi-GPU serving benchmarks with locked-clock attribution, A/B configs, raw logs, and a replay benchmark built from 5,130 real agent requests.
- **[rtx-5090-p2p-pex88096-consumer-platform](https://github.com/Harry-2546/rtx-5090-p2p-pex88096-consumer-platform):** 4× RTX 5090 behind a PEX88096 PCIe switch on a consumer board. Covers the BAR/MMIO fixes, Gen4 ×16 on every link, and 28.6 / 56.5 GB/s uni/bi P2P per pair.
- **[Llama-Guard-3-8B-fairness-lora](https://huggingface.co/harry2546/Llama-Guard-3-8B-fairness-lora):** LoRA on 160K CivilComments examples. AUROC 0.709 → 0.930, macro-F1 0.640 → 0.838.

#### Stack

Python · C/C++ · CUDA (CuTe DSL) · PyTorch · vLLM · FlashInfer · NCCL · Docker · Kubernetes · Slurm · Postgres + pgvector

[LinkedIn](https://www.linkedin.com/in/jinghan-zhang-nu/) · [Hugging Face](https://huggingface.co/harry2546)
