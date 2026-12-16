---
title: "Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness"
authors:
  - "Ruoling Qi"
  - "Yirui Liu"
  - "Xuaner Wu"
  - "Zimo Zhang"
  - "Yuxin Jin"
  - "Jiawei Shao"
  - "Yin Chen"
year: 2026
venue: "arXiv preprint, cs.AI, v1 (PDF stamp 11 Dec 2026; first announced in the Tue 15 Dec 2026 listing); Shanghai Jiao Tong University and Institute of Artificial Intelligence (TeleAI), China Telecom"
arxiv: "2612.19499"
doi: null
source: "https://arxiv.org/abs/2612.19499"
version_reviewed: "arXiv v1 PDF read 2026-12-16: abstract, 1 (introduction, key insight, requirements, contributions), 2 (background, skimmed), 4.1-4.2 (protocol and two-color radix tree, the pool-scoped view_req_to_token table, visibility-aware KV management, hybrid and sparse-attention support), 6.1 (setup) and the task-effectiveness tables (Tables 1-2), 6.5 and the page-size sensitivity figure, and the conclusion. The cache-management and scheduling subsections, the online replay figures and the appendices were skimmed"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "prefix-caching"
  - "kv-cache"
  - "context-management"
  - "agent-harness-runtime"
seed_rank: 2898
seed_batch: "frontier-2026-12-16"
reviewed: "2026-12-16"
pool: "agents"
relevance_score: 8
lineage: agent-kv-serving
cites:
  - title: "SGLang: Efficient Execution of Structured Language Model Programs"
    url: "https://arxiv.org/abs/2312.07104"
    year: 2024
    arxiv: "2312.07104"
    doi: null
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: null
  - title: "MemGPT: Towards LLMs as Operating Systems"
    url: "https://arxiv.org/abs/2310.08560"
    year: 2023
    arxiv: "2310.08560"
    doi: null
  - title: "Cache Engineering for Agents"
    url: "https://arxiv.org/abs/2610.28577"
    year: 2026
    arxiv: "2610.28577"
    doi: null
see:
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "004-memgpt-towards-llms-as-operating-systems"
  - "1540-tail-replay-escaping-the-curse-of-linear-attention-in-prefix-caching-f"
  - "1142-recache-efficient-kv-cache-reuse-and-compression-for-tool-aug"
---

# Just Redefine the Portal: Freeing Agent Context Management from Prefix-Cache Awareness

## One-sentence takeaway

Instead of editing the prompt text, which breaks exact prefix matching and forces a re-prefill, let the agent harness send the unchanged prompt together with a per-token visibility bit sequence: the serving engine matches prefixes against the unchanged history, attends only over the visible tokens, and can evict the KV pages of hidden tokens from GPU memory. Built into SGLang as PORTAL, this keeps cache hit rates around 98% under existing context policies, cuts uncached prefill tokens by 63.3–86.0%, and serves 1.60–2.45× faster than re-prefill.

## Why it matters here

Broadside agent loops that prune, restore or compact their own history pay for every edit twice: once in lost prefix reuse, and once in the prefix-aware heuristics harnesses adopt to avoid it (delayed batch pruning, edits only to newly appended output), which keep stale context in the prompt. PORTAL moves that trade-off into the serving interface, so the context policy can be chosen for answer quality and the cache follows. The engineering content is also a clean lesson in interface design: one extra bit per token, plus a second view table in the engine, removes a coupling that neither layer could fix alone. The same authors wrote Tail-Replay (1540), the library's earlier prefix-caching card for hybrid models, so this continues that line. The Broadside reading is this card's, not the paper's.

## Key ideas

- **Visibility instead of deletion.** The protocol carries a stateless triple: the unchanged history, a binary visibility sequence and a switch indicator. Hidden tokens stay in the canonical token sequence, so the prefix still matches, but they are skipped by attention. Because reused suffix KV keeps its original content and positions, visibility is not a bit-exact copy of text pruning; the paper reports comparable or higher task pass rates.
- **Two-color radix tree.** Visibility-controlled KV entries are kept as separate ("black") nodes in a shared radix tree alongside ordinary ("white") prefixes, so mixing visibility-controlled and ordinary requests neither pollutes the cache silently nor forces re-prefill, and the primitive composes with existing pruning, restoring and compaction.
- **A second view table keeps FA3 and CUDA Graphs.** Token-level visibility breaks three assumptions behind SGLang's `req_to_token` table (one-to-one token/KV correspondence, every stored slot visible, page alignment). PORTAL keeps the original table for RoPE positions and radix-tree updates, and adds a pool-scoped `view_req_to_token` table holding only visible slots for FlashAttention-3 and CUDA-Graph decoding, switching the FA3 logical page size to 1 when a batch has mixed pages. No custom kernels or KV copies.
- **Visibility-aware memory and scheduling.** HBM eviction is decoupled from radix-tree deletion: fully hidden interior pages can leave GPU memory while their tree nodes and host backups stay, and sparse-aware scheduling uses the freed HBM to admit more requests. Under tight HBM on the 36K-token SWE-bench trace, the paper reports the average decode batch holding at 3.2–3.6 where the baselines fall to near 1.
- **Results.** On Qwen3-Coder-30B, SWE-bench Verified pass rate is 38.80% with Headroom-PORTAL against 36.60% for Full and 35.00% for Headroom-AKV, with cache hit rates of 97–98%. Across four models uncached prefill falls by 66.8–86.0% under Headroom. End-to-end serving is 1.60–2.45× faster than re-prefill and 1.62–18.12× faster than AKV, with under 0.6% TPOT overhead. Hybrid models (GDN, KDA) are supported by applying sparse loading and eviction only to the full-attention component, since recurrent checkpoints cannot be masked at interior tokens.

## Caveats

Visibility control changes the attention result relative to physically deleting text, so quality parity is empirical, not guaranteed. PORTAL does not decide what to hide; the harness policy still does. Evaluation is SGLang on four H100s at TP = 4, with AKV compared under its own constraints (page size 1, HBM-only). The abstract lists four models and the setup names five including Qwen4-35B-A3B-FP8 (appendix). No code URL is given in the paper.

## Links

- arXiv: https://arxiv.org/abs/2612.19499
- PDF: https://arxiv.org/pdf/2612.19499
