---
title: "The bitter lesson for agent memory"
authors:
  - "Arjun Kumar"
year: 2026
venue: "Hatchery blog post (essay plus benchmark study), 2 Dec 2026"
arxiv: null
doi: null
source: "https://hatchery.build/blog/the-bitter-lesson-for-agent-memory"
version_reviewed: "web 2026-12-02, full post read 2026-12-06 (survey, setup, benchmarks, results, discussion, proposed design)"
topics:
  - "provenance-first-agent-memory"
  - "continual-agent-skills"
  - "model-vs-harness"
  - "agent-harness-runtime"
  - "agent-memory-benchmarks"
seed_rank: 2819
seed_batch: "frontier-2026-12-06"
reviewed: "2026-12-06"
pool: "agents"
relevance_score: 9
lineage: agent-memory
cites:
  - title: "The Bitter Lesson"
    url: "http://www.incompleteideas.net/IncIdeas/BitterLesson.html"
    year: 2019
    arxiv: null
    doi: null
  - title: "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory"
    url: "https://arxiv.org/abs/2504.19413"
    year: 2025
    arxiv: "2504.19413"
    doi: null
  - title: "LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory"
    url: "https://arxiv.org/abs/2410.10813"
    year: 2024
    arxiv: "2410.10813"
    doi: null
  - title: "LongMemEval-V2: Evaluating Long-Term Agent Memory Toward Experienced Colleagues"
    url: "https://arxiv.org/abs/2605.12493"
    year: 2026
    arxiv: "2605.12493"
    doi: null
  - title: "Beyond a Million Tokens: Benchmarking and Enhancing Long-Term Memory in LLMs"
    url: "https://arxiv.org/abs/2510.27246"
    year: 2025
    arxiv: "2510.27246"
    doi: null
  - title: "Sleep-time Compute: Beyond Inference Scaling at Test-time"
    url: "https://arxiv.org/abs/2504.13171"
    year: 2025
    arxiv: "2504.13171"
    doi: null
  - title: "The components of agent memory (Anthropic)"
    url: "https://www.anthropic.com/research/components-of-agent-memory"
    year: 2026
    arxiv: null
    doi: null
---

# The bitter lesson for agent memory

## One-sentence takeaway

An agent with no memory pipeline at all, just read-only SQL and SQLite FTS5 search over its own immutable event log, matches or beats specialised memory systems on DolphinBench, LongMemEval V1, BEAM (100K–10M tokens) and Continual Learning Bench, its lead grows with model capability, and sleep-time "dreaming" wikis help weaker models but add nothing for the strongest ones.

## Why it matters here

This is the cleanest evidence yet for the provenance-first position Broadside keeps returning to: keep the authoritative record, avoid lossy generated intermediates, and let the model do the compression at query time. The post's argument is that encoding and consolidation guess at future queries and throw information away; agentic search over a lossless log defers that choice until the query is known. It lands next to 2653 (grepmem, "forget freely, grep later") and 2631 (auditable memory under change), and it gives a model-vs-harness reading for memory: hand-built memory structure is a crutch for weaker models and dead weight for frontier ones. The proposed L0/L1/L2 hierarchy (materialised views and pointers derived from an immutable log) is also exactly the shape of an ano-style columnar event store with derived views. These bridges are this card's reading, not the post's.

## Key ideas

- **Setup.** No encoding or consolidation step. Multi-session benchmarks get four tools over per-session SQLite logs (`sessions_list`, `sessions_search` via FTS5, `sessions_read` for a verbatim turn window, `sessions_query` for read-only SQL); single-session benchmarks get `describe`, `search` and `query` over one event log.
- **Beats specialised systems.** DolphinBench (600 tasks, GPT-5.6 Luna): raw logs 85.7% at $4.73, vs Graphon 84.0% at $11.84 and Mem0 70.7% at $96.21. Leads LongMemEval V1 (94.6% S, 92.2% M) and all four BEAM sizes up to 10M tokens. On LongMemEval V2 it scores 79.8%, behind AgentRunbook-C (81.2%), which also searches raw transcripts.
- **Scales with the model.** DolphinBench goes 87.2% ($2.47) → 90.5% ($20.32) → 93.8% ($36.38) from GPT-6 Luna to GPT-6.1 Terra to GPT-6.1 Sol, beating bare 500K-token in-context learning at every tier for roughly a tenth of the cost. The gain widens with history size: +6.4 points on BEAM-100K, +9.9 on BEAM-1M, +13.8 on BEAM-10M (53.2% → 67.0%).
- **Dreaming vs logs.** On Continual Learning Bench database_exploration (40 stateful SQL episodes with a mid-run schema migration), raw logs raise mean reward from 0.422 to 0.768 (Opus 5.5) and 0.282 to 0.727 (GPT-6.1 Terra) over stateless. Adding Anthropic-style sleep-time wiki consolidation helps Sonnet 5.5 (+0.227), Haiku 5.5 (+0.134) and GPT-6 Luna (+0.118), is within run spread on GPT-6.1 Sol (+0.039), and is slightly negative on GPT-6.1 Terra (−0.004) and Opus 5.5 (−0.011).
- **Proposed design.** Memory as derived views over an immutable log: L0 hot cache (materialised views, zero hops, cached facts carry references to the events they came from and are invalidated by contradicting events), L1 index ("high-scent" pointers, one hop), L2 the lossless event log. Framed as maximising the epistemic value of search.

## Caveats

A vendor essay (Hatchery sells memory benchmarking), not a peer-reviewed paper. The L0/L1/L2 design is proposed only; the post says implementation and evaluation are left for a future piece. Prompts for BEAM-100K/500K/1M were tuned on 20 BEAM-100K questions. Graphon V1 and Supermemory numbers are self-reported by those vendors. Continual Learning Bench uses one 40-episode suite, with means over 5 runs (3 for Sonnet 5.5 raw logs). Latency is acknowledged as the cost of searching at query time, and only dollar cost is reported. Model names are as given in the post.

## Links

- Post: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- Markdown version: https://hatchery.build/blog/the-bitter-lesson-for-agent-memory.md
- Benchmark code: https://github.com/clavia-labs/agent-memory-benchmarks
- Tardigrade log library docs: https://tardigrade.sh/docs/libraries/log
