---
title: "Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review"
authors:
  - "Gurjot Singh"
  - "Shreyas Mahajan"
  - "Ishpuneet Singh"
  - "Maninder Singh"
year: 2026
venue: "arXiv preprint (cs.CR)"
arxiv: "2612.03697"
doi: null
source: "https://arxiv.org/abs/2612.03697"
version_reviewed: "v1 (2 Dec 2026), arXiv HTML read (introduction, methodology, models, discussion and limitations, CacheBlend appendix summary)"
topics:
  - "agent-tokenization-and-caching"
  - "cross-context-kv-reuse"
  - "inference-fidelity"
  - "multi-agent-software-engineering"
  - "agent-failure-localization"
seed_rank: 2802
seed_batch: "frontier-2026-12-04"
reviewed: "2026-12-04"
pool: "agents"
relevance_score: 8
cites:
  - title: "Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review"
    url: "https://arxiv.org/abs/2612.03697"
    year: 2026
    arxiv: "2612.03697"
    doi: null
  - title: "KVCOMM: Online Cross-context KV-cache Communication for Efficient LLM-based Multi-agent Systems"
    url: "https://arxiv.org/abs/2510.12872"
    year: 2025
    arxiv: "2510.12872"
    doi: null
  - title: "CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion"
    url: "https://arxiv.org/abs/2405.16444"
    year: 2025
    arxiv: "2405.16444"
    doi: null
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: "10.1145/3600006.3613165"
see:
  - "185-cacheblend-fast-large-language-model-serving-for-rag-with-ca"
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "2780-prefixchain-compact-prefix-caching-for-hybrid-llms"
---

# Fast but Forgetful: Cross-Agent KV Reuse Breaks Decision Fidelity in LLM Security Review

## One-sentence takeaway

In a generator→validator security-review pipeline, approximate cross-context KV reuse (KVCOMM) admits 65.8% of validator calls to reuse for a mean 2.52× TTFT speedup, but versus identical-input dense inference it changes 40.6–85.7% of security reports and silences 21.7–89.5% of dense findings (creating at most 5.3% new ones), with 85.5–93.0% of silenced findings flipping from FAIL to NOT APPLICABLE; CacheBlend shows the same pattern.

## Why it matters here

Broadside tracks cache reuse for agents mainly as a speed and cost lever (002, 083, 2780, 2801). This is the clearest counter-evidence in the library that *non-prefix, approximate* reuse is not behaviorally neutral when the reused content is the evidence the downstream agent is judging. The practical rule it suggests: exact prefix caching is safe by construction; position-independent or blended reuse needs a fidelity check against dense inference on the decisions that matter, not just on aggregate accuracy, because aggregate recall can hold while individual true positives vanish. This reading is the card's own.

## Key ideas

- **Framing.** An inference-fidelity study: model, code, prompt and decoding (greedy, fixed seed) are held fixed and approximate reuse is compared with identical-input exact dense inference, so any decision change is caused by reuse.
- **Pipeline.** One upstream agent generates code; a downstream validator reviews it under a different system prompt against an authentication-oriented rule policy with PASS / FAIL / NOT APPLICABLE verdicts.
- **Scale.** 533 paired gate-hit executions over three open-weight models (Qwen2.5-3B-Instruct, Llama-3.2-3B-Instruct, Qwen2.5-Coder-7B-Instruct) on the VIBE behavioral set, plus PrimeVul for externally labeled vulnerabilities.
- **Directional failure.** Silenced findings mostly become NOT APPLICABLE ("the rule's subject is absent") rather than PASS, a drift a FAIL→PASS analysis would miss. The code-specialized model loses findings; the general models replace lost findings with different ones.
- **Not KVCOMM-specific.** CacheBlend, a structurally different chunk-fusion method on a separate vLLM stack, reproduces the decision deviation; on PrimeVul both mechanisms suppress some dense detections that match labeled CWEs. Stricter reuse gating did not restore fidelity.

## Caveats

Dense inference is an execution reference, not a ground-truth security oracle, and the 3B–7B models are weak standalone vulnerability detectors, so results should not be extrapolated to capable reviewers. Small true-positive denominators on PrimeVul; VIBE findings concentrated in few artifacts. One two-agent topology and one policy; reversing rule order roughly halves silencing for Qwen2.5-Coder-7B. The mechanism behind the FAIL→NOT APPLICABLE shift is not established, and only entropy thresholding is tried as a mitigation. Exact prefix caching is not what is being tested.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.03697
- PDF: https://arxiv.org/pdf/2612.03697
- KVCOMM (reuse method studied): https://arxiv.org/abs/2510.12872
