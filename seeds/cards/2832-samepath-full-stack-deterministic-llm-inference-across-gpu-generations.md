---
title: "SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors"
authors:
  - "Yifei Wang"
  - "Jianxing Qin"
  - "Hancheng Ye"
  - "Qinsi Wang"
  - "Tingjun Chen"
  - "Hai \"Helen\" Li"
  - "Danyang Zhuo"
  - "Yiran Chen"
year: 2026
venue: "arXiv preprint, cs.DC (cross-list cs.OS), v1 7 Dec 2026"
arxiv: "2612.11575"
doi: null
source: "https://arxiv.org/abs/2612.11575"
version_reviewed: "arXiv v1, submitted 7 Dec 2026; abstract, fragility study, design of the three tiers, bit-exactness tables, throughput results and scope/limitations read 2026-12-08"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "inference-determinism"
  - "rl-rollout-serving"
  - "evaluation-reproducibility"
seed_rank: 2832
seed_batch: "frontier-2026-12-08"
reviewed: "2026-12-08"
pool: "agents"
relevance_score: 8
lineage: prefix-cache-reproducibility
cites:
  - title: "Defeating nondeterminism in LLM inference"
    url: "https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/"
    year: 2025
    arxiv: null
    doi: null
  - title: "Deterministic, Reproducible Inference in Exact Integer Arithmetic, and Verifiable Distributed Inference as Its Consequence"
    url: "https://arxiv.org/abs/2611.13730"
    year: 2026
    arxiv: "2611.13730"
    doi: null
see:
  - "2555-deterministic-reproducible-inference-in-exact-integer-arithmetic"
---

# SamePath: Full-Stack Deterministic LLM Inference Across GPU Generations and Vendors

## One-sentence takeaway

SamePath makes BF16 LLM serving bit-identical in tokens and log-probabilities across NVIDIA generations and across NVIDIA and AMD, prefix caching, dynamic batching, tensor parallelism and speculative decoding included, by enforcing one invariant at every layer of the stack (each output value is computed by the same arithmetic operations in the same order), while retaining 60–81% of default non-deterministic throughput within a GPU family and up to 55% across vendors.

## Why it matters here

The reproducibility thread in the library (1641 cache-induced divergence amplified by quantization, 2704 serving shortcuts that flip graded answers, 2820's bitwise-identical RL rollouts) has so far been about one engine on one GPU type. SamePath pushes the guarantee across hardware, which matters for agent evaluation and rehearsal loops that mix GPU generations or vendors: the 12-06 hand-off about prefix caching breaking greedy reproducibility of airline-agent transcripts is the same class of problem seen from the serving side. Its cross-vendor tier uses exact integer matrix products, the same idea as 2555 (deterministic inference in exact integer arithmetic). These bridges are this card's reading.

## Key ideas

- **One invariant, five layers.** Non-determinism leaks from scheduling, speculative decoding and parallelism in the runtime, from kernels and compilers, and from hardware (tensor-core accumulation trees, approximate special functions, warp widths). SamePath separates a "numerics plan" from execution and validates it with multi-level check gates against a reference archive, so runtime features such as prefix caching and speculation cannot silently take a different arithmetic path.
- **Three tiers that trust progressively less hardware.** Family: NVIDIA Hopper and Blackwell, keeps native BF16 matrix units. Cross: Ampere to Blackwell, rebuilds linear layers from exact int8 matrix products and other dot products as ordered FP32 FMA chains. XV: NVIDIA plus AMD, trusts exact integer matrix products and IEEE-754 basic arithmetic, and computes special functions and reductions in software. Different tiers follow different arithmetic sequences, so they produce different bit streams.
- **Scale of the check.** Eight GPUs (A100, L40S, H100, H200, B200, RTX PRO 6000, MI325X, MI300X) and four BF16 models (Qwen3-8B dense, Qwen3.5-4B and Qwen3.8-27B hybrid linear attention, Qwen3.6-35B-A3B hybrid MoE). In Table 3(a) all tiers together match their reference archives on 13,881/13,881 comparisons. In the XV runtime-feature table, prefix caching (4B, 8B) matches the MI325X archive on 256/256 comparisons on each of H100, H200 and B200.
- **Cross-vendor gap today.** On 1,819 MATH-500 and GSM8K problems (up to 4,096 generated tokens), default non-deterministic SGLang produces zero identical responses between H200 and MI325X; XV reproduces all 1,819 Qwen3.5-4B responses across MI325X, H200 and B200 without measurable accuracy loss.
- **Throughput.** SamePath retains 60–81% of default non-deterministic throughput under Family and up to 55% under XV, and outperforms SGLang's same-GPU deterministic mode by up to 2.6× (Family) and 2.0× (XV). On B200, Family keeps 64% of default throughput (7,075 tok/s) while vLLM's batch-invariant mode drops to 35% (4,227 vs 11,997 tok/s) and disagrees with its own H100 outputs on all 64 responses; in the authors' H100 runs, vLLM's batch-invariant mode also failed to start on the Gated DeltaNet hybrid models.

## Caveats

The paper says code "will be released" at github.com/Afterglow231/SamePath; the repository exists (created 7 Dec 2026) but was not inspected for completeness. Scope is unmodified BF16 forward passes, single-GPU serving and tensor-parallel degrees dividing four; FP8/FP4 checkpoints, pipeline and expert parallelism, and end-to-end RL backward passes are future work. All four checkpoints are from the Qwen family. Chunked prefill of long prompts was not exercised end to end. Performance headroom remains: the Blackwell int8 kernel is still 6.1× slower than BF16 cuBLAS at M = 4,096, and ordered-FP32 prefill attention leaves 8,192-token prompts at 14–18% of default input throughput. The H200 vs MI325X default-SGLang comparison includes sampling randomness, since default SGLang does not apply per-request seeds.

## Links

- arXiv: https://arxiv.org/abs/2612.11575
- PDF: https://arxiv.org/pdf/2612.11575
- Code (repository): https://github.com/Afterglow231/SamePath
