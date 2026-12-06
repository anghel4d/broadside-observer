---
title: "Qwen4-35B-A3B on vLLM: Day-0 Support"
authors:
  - "vLLM Team"
  - "Inferact"
year: 2026
venue: "vLLM blog (day-0 model support post), 4 Dec 2026"
arxiv: null
doi: null
source: "https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b"
version_reviewed: "web 2026-12-04, full post read 2026-12-06 (architecture, serving, overhead work, zero-mismatch RL tables)"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "kv-serving"
  - "rl-rollout-serving"
  - "hybrid-linear-attention"
seed_rank: 2820
seed_batch: "frontier-2026-12-06"
reviewed: "2026-12-06"
pool: "agents"
relevance_score: 8
cites:
  - title: "Qwen4-35B-A3B on vLLM: Day-0 Support"
    url: "https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b"
    year: 2026
    arxiv: null
    doi: null
  - title: "Gated Delta Networks: Improving Mamba2 with Delta Rule"
    url: "https://arxiv.org/abs/2412.06464"
    year: 2024
    arxiv: "2412.06464"
    doi: null
  - title: "Inkling 2 Mini on vLLM: Day-0 Support for a Looped Model"
    url: "https://vllm.ai/blog/2026-11-20-inkling2-mini"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2680-introducing-inkling-2-mini"
---

# Qwen4-35B-A3B on vLLM: Day-0 Support

## One-sentence takeaway

vLLM's day-0 post for Qwen4-35B-A3B (35B total / 3B active MoE, 1M-token native context) shows a full 1M-token context fitting on one GPU, because only 10 of 40 layers keep a KV cache and that cache is NVFP4 (8 GiB per 1M tokens vs 80 GiB for BF16 full attention), and it shows bitwise-identical RL rollouts against the trainer (0 / 682,536 mismatched bits over 10 DAPO steps) with prefix caching, NVFP4 KV, MTP and CUDA graphs all left on, at 92.7% of normal rollout throughput.

## Why it matters here

Two standing threads meet here. For agent caching, the KV bill of a long agent session is now set by architecture plus a trained-for low-precision cache: 3 Gated DeltaNet layers keep a fixed-size state, 1 sparse-attention layer keeps NVFP4 KV, and a 20B-parameter N-gram table lives in host memory. Prefix-cache capacity planning (2680's per-pass KV, the KV-residency cards) has to be redone per layer type. For rehearsal and practice loops, batch invariance makes rollout and trainer agree to the bit while keeping the production serving stack, prefix caching included, so "did the policy change or did the engine?" stops being a confound in RL on agent traces. The vLLM team also ships the bring-up as a reusable workflow skill. These bridges are this card's reading.

## Key ideas

- **Architecture.** 40 layers in 10 blocks of 3 Gated DeltaNet layers plus 1 Qwen Sparse Attention (QSA) layer, each followed by a 256-expert (top-8) MoE plus a shared expert. QSA's indexer scores context in 4-token blocks and each query attends to the top 512 blocks (2,048 tokens) plus the current partial block. Hashed bigram/trigram lookups into a 20B-parameter N-gram table at layer 2; 4-stream gated residuals; one MTP layer drafts 3 tokens.
- **Memory.** Trained-for NVFP4 KV is 3.6× smaller than BF16. vLLM keeps the 20.5 GB (FP8 checkpoint) N-gram table in pinned host memory and gathers the few rows each token needs on a side stream during the preceding layer.
- **Small-model overhead.** A single-request decode step (verify 4 positions, draft 3) takes about 4 ms on a B300, so CPU work, launch gaps and sampling dominate. Fixes: MTP draft steps 2–3 replay as one CUDA graph after an in-place GPU metadata update; exact top-k/top-p masking split across SMs (the old kernel could use at most 4 of 148 SMs on a 4-position verify); programmatic dependent launch keeps three kernels of the gated-residual chain resident at once.
- **Measured serving.** One B300, FP8: 514 tokens/s per request at 1 concurrent request (P50 TPOT 1.91 ms, TTFT 46 ms), 336 tokens/s at 4. MTP accepts 2.25 tokens per step on average at 1 request.
- **Zero-mismatch RL.** With batch invariance off, 97.8% of generated tokens (4,005 / 4,096) diverge between vLLM rollout and the trainer. With it on, on GB200 with SkyRL + vLLM + Megatron-LM (mLite): 0 / 682,536 bit mismatches over 10 DAPO-Math-17K steps. Cost on one GB200: 92.7% (c=32) and 89.2% (c=64) of rollout throughput, and 88.5% / 79.4% for uncached 8K-in / 1K-out at c=1 / c=32.

## Caveats

An engine-integration post from the vLLM team and Inferact, not a paper. All numbers are theirs on single B300 or GB200 nodes with SPEED-Bench prompts or one RL recipe. Model quality is not evaluated here. The batch-invariance cost is measured on one GPU type, and the zero-mismatch result covers 10 training steps of one task. The "1M context on one GPU" claim depends on host memory holding the N-gram table. Qwen's own model card and any technical report were not read for this card.

## Links

- Post: https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b
- Zero-mismatch RL code, recipes and skill: https://github.com/Inferact/zero-mismatch-rl
- vLLM recipe: https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B
- Model: https://huggingface.co/Qwen/Qwen4-35B-A3B
- MTP in-place metadata PR: https://github.com/vllm-project/vllm/pull/58449
- Parallel sampling-mask PR: https://github.com/vllm-project/vllm/pull/66792
