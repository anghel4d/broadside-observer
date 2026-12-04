---
title: "AutoCache: Agentic Search for LLM Prefix Cache Compression"
authors:
  - "Chi-Chih Chang"
  - "Chien-Yu Lin"
  - "Yahya Emara"
  - "Ziang Song"
  - "Zihao Lin"
  - "Xilai Dai"
  - "Xuan Kelvin Zou"
  - "Kai-Chiang Wu"
  - "Carole-Jean Wu"
  - "Yang Song"
  - "Qifan Wang"
  - "Ziheng Jiang"
  - "Mohamed S. Abdelfattah"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2612.03651"
doi: null
source: "https://arxiv.org/abs/2612.03651"
version_reviewed: "v1 (2 Dec 2026), arXiv HTML read (introduction, setup, main results, discovered mechanisms, ablations)"
topics:
  - "agent-tokenization-and-caching"
  - "prefix-caching"
  - "kv-cache-compression"
  - "hybrid-linear-attention"
  - "agentic-program-search"
seed_rank: 2801
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 8
cites:
  - title: "AutoCache: Agentic Search for LLM Prefix Cache Compression"
    url: "https://arxiv.org/abs/2612.03651"
    year: 2026
    arxiv: "2612.03651"
    doi: null
  - title: "PrefixChain: Compact Prefix Caching for Hybrid LLMs"
    url: "https://arxiv.org/abs/2611.40264"
    year: 2026
    arxiv: "2611.40264"
    doi: null
  - title: "Marconi: Prefix Caching for the Era of Hybrid LLMs"
    url: "https://arxiv.org/abs/2411.19379"
    year: 2025
    arxiv: "2411.19379"
    doi: null
  - title: "SGLang: Efficient Execution of Structured Language Model Programs"
    url: "https://arxiv.org/abs/2312.07104"
    year: 2024
    arxiv: "2312.07104"
    doi: null
  - title: "RULER: What's the Real Context Size of Your Long-Context Language Models?"
    url: "https://arxiv.org/abs/2404.06654"
    year: 2024
    arxiv: "2404.06654"
    doi: null
see:
  - "2780-prefixchain-compact-prefix-caching-for-hybrid-llms"
  - "2656-frontierreplay-split-free-exact-prefix-caching-for-hybrid-language-model"
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "002-efficient-memory-management-for-large-language-model-serving"
---

# AutoCache: Agentic Search for LLM Prefix Cache Compression

## One-sentence takeaway

A coding agent (Claude Code on Claude Opus 5) searching over compress()/decompress() programs inside SGLang's prefix-cache path finds model- and workload-specific cache codecs, reaching 291.1× KV-cache compression on Qwen3.5-9B at 32K RULER (vs 16.0× for the strongest baseline, KVTC) at about 95% retained accuracy, and 222.6× whole-cache compression once it also compresses the hybrid model's recurrent state, which it finds to be low-rank per head.

## Why it matters here

Agent sessions live or die on prefix-cache capacity, and hybrid linear-attention models make the cache heterogeneous (full KV, sliding-window KV, recurrent state). AutoCache is the companion to 2780 (PrefixChain) from two days ago: PrefixChain hand-designs low-rank residual chains for recurrent checkpoints; AutoCache lets an agent discover a codec and independently finds low-rank structure in the recurrent state itself. It is also a live example of the "agent as systems engineer" loop that 2803 (RSInfer) builds an engine for. The bridges to 2780, 2656 and 2803 are this card's reading.

## Key ideas

- **Abstraction.** Candidates implement only compress() and decompress(); the framework handles architecture-specific state extraction, storage and restore in SGLang and measures persisted-byte savings plus accuracy, under a 10 GB/s decompression-bandwidth floor so the search cannot win with codecs too slow to restore.
- **Search loop.** Three parallel proposer sessions per iteration, a development-evaluation quota of three submissions per session, label-stripped dev samples in the workspace, validation/test never exposed; 20 iterations per campaign; an epsilon-greedy controller assigns parents.
- **Models and workloads.** Four hybrid models (Qwen3.5-9B, Nemotron-3.5-L-30B, Ling-3.0-tiny, Gemma-4-12B) on RULER and MRCR at 32K; baselines KIVI, TurboQuant, KVTC and xKV (KV-only). AutoCache beats the strongest baseline on every model–workload pair; gains are smaller on Ling (MLA) and Gemma (KV sharing), whose KV is already compact, and MRCR is harder than RULER for every method.
- **Whole-cache view.** Once KV is compressed hard, the small recurrent or sliding-window state becomes the bottleneck; jointly compressing it is what lifts whole-cache ratios.
- **What the agent found.** Joint low-rank projection across all layers' keys and values, cross-token prediction, entropy-coded residuals, extra bits for tokens poorly captured by the basis; a RULER-specific token-protection policy that, on repetitive haystacks, ends up protecting the needle, which the authors read as a weakness of synthetic long-context benchmarks.
- **Ablations.** Model/data access and dev evaluations each raise the best ratio found; without the bandwidth gate the search drifts to compact but slow-to-restore designs.

## Caveats

Quality is RULER and MRCR at 32K, not multi-turn agent task success, and the RULER-specific protection policy shows the search can exploit benchmark structure. Codecs are per model and per workload, so each deployment needs its own search campaign (ablation campaigns alone were about 20 hours for 10 iterations on four H100s for evaluation). The headline ratios count only persisted bytes subject to the bandwidth floor; end-to-end TTFT under real serving load is not the focus. The "first to exploit low-rank recurrent state" claim is the authors'; 2780 compresses residuals between recurrent checkpoints, a related but different target. No code link on the abstract page.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.03651
- PDF: https://arxiv.org/pdf/2612.03651
- HTML full text: https://arxiv.org/html/2612.03651
