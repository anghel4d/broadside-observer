---
title: "When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift"
authors:
  - "Dawei Ren"
  - "Yan Zhang"
year: 2026
venue: "arXiv preprint (cs.CL)"
arxiv: "2611.40585"
doi: null
source: "https://arxiv.org/abs/2611.40585"
version_reviewed: "v1 (30 Nov 2026), arXiv HTML read (introduction, contributions, related work, limitations); headline numbers from the abstract"
topics:
  - "provenance-first-agent-memory"
  - "memory-staleness"
  - "truth-maintenance"
  - "tool-using-agents"
  - "memory-poisoning"
seed_rank: 2782
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 9
cites:
  - title: "When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift"
    url: "https://arxiv.org/abs/2611.40585"
    year: 2026
    arxiv: "2611.40585"
    doi: null
  - title: "StaleBench: Isolating Stale Retrieval in Agent Memory, and Pricing the Fix"
    url: "https://arxiv.org/abs/2611.19752"
    year: 2026
    arxiv: "2611.19752"
    doi: null
  - title: "MemTX: Transactional Belief Commit for Stateful Agent Memory"
    url: "https://arxiv.org/abs/2607.23929"
    year: 2026
    arxiv: "2607.23929"
    doi: null
  - title: "Supersede: Diagnosing and Training the Memory-Update Gap in LLM Agents"
    url: "https://arxiv.org/abs/2606.27472"
    year: 2026
    arxiv: "2606.27472"
    doi: null
  - title: "AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents"
    url: "https://arxiv.org/abs/2407.18901"
    year: 2024
    arxiv: "2407.18901"
    doi: null
  - title: "MemGPT: Towards LLMs as Operating Systems"
    url: "https://arxiv.org/abs/2310.08560"
    year: 2023
    arxiv: "2310.08560"
    doi: null
  - title: "A-MEM: Agentic Memory for LLM Agents"
    url: "https://arxiv.org/abs/2502.12110"
    year: 2025
    arxiv: "2502.12110"
    doi: null
  - title: "Zep: A Temporal Knowledge Graph Architecture for Agent Memory"
    url: "https://arxiv.org/abs/2501.13956"
    year: 2025
    arxiv: "2501.13956"
    doi: null
see:
  - "2632-stalebench-isolating-stale-retrieval-in-agent-memory-and-pricing-the-fix"
  - "004-memgpt-towards-llms-as-operating-systems"
  - "069-a-mem-agentic-memory-for-llm-agents"
---

# When Nothing Announces the Change: Derivation-Certificate Memory under Silent Environment Drift

## One-sentence takeaway

When databases and APIs change between episodes with no signal, similarity-retrieved agent memory collapses (0.834 → 0.184 accuracy, stale answers on 100% of drifted answer episodes, 143 wrong-target actions), while storing each note with read-only "derivation certificates" of the live premises that warranted it, and re-checking them at read time, limits the loss to about 10 points, rejects 537/537 stale certificates and cuts wrong-target actions to one.

## Why it matters here

This makes provenance-first memory *operational*: a note is not just tagged with where it came from, it carries the minimal checkable premises that justified it, and it is reusable only while those premises still hold in the live world. That is truth maintenance (justification-based, read-time) applied to tool-using agents, and it reframes staleness as an economic choice among trusting, verifying and re-solving. The paired stable/drift design (per-task difference-in-differences) is also a template for how Broadside should evaluate its own memory: measure drift-specific loss against an identical stable arm, not raw accuracy. Successor in spirit to 2632 (StaleBench), and complementary to 2756 (provenance-gated memory) and 2779 (git-harness memory provenance links). These bridges are this card's reading.

## Key ideas

- **Silent drift.** Prior maintenance systems (write-time truth maintenance, event-driven drift benchmarks, transactional verifiers) assume change announces itself; under silent drift no write ever arrives, so invalidation never fires and graph-consistency checks pass vacuously. Validity can only be established at read time by probing the environment.
- **StaleWorld.** 787 executable AppWorld tasks across 3,608 materialized worlds with paired stable and drift arms, audited current-world gold (upstream gold goes stale after mutations), answer-preserving noise arms, global drift and unseen templates.
- **DCM family.** DCM-Core: minimal operator-level certificates, with exact-dependency and cheaper bounded-horizon boundary certificates and a read-time guard against poisoned or self-contradictory notes. DCM-Auto: LLM-synthesised read-only Python verifiers inside a write-intercepting sandbox with solve-cost gates. DCM-Repair: witness-guided revision from live premise diffs plus anchor-gated replay of verified action trajectories.
- **Headline numbers (700 covered tasks).** DCM-Core: 0.807 → 0.706, beating memoryless re-solving at 25.7% lower cost; 0 stale acceptances; 1 vs 143 wrong-target actions; 0/3,271 noise false suspensions. DCM-Repair: 0.723 post-drift across 11 policies and 0.891 on stochastic streams (+19.0 points over TTL at 40–48% lower cost). DCM-Auto transfers zero-prior to 29 unseen templates.

## Caveats

Everything runs on AppWorld's local SQLite/FastAPI services; real APIs add jitter, rate limits, read side effects and concurrent writers that are not modelled. The cheap boundary certificates are sound only under bounded-rank perturbations, not arbitrary adversarial edits, and LLM-synthesised verifiers can occasionally miss a secondary premise. DCM-Core's headline sweeps use a precomputed per-task gate rather than runtime pricing. Backbones are Qwen-family models (Qwen3.8-27B dense and Qwen3.6-35B-A3B MoE). Two authors, very dense paper; I took the headline numbers from the abstract and checked the setup and limitations in the HTML, not every table.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.40585
- PDF: https://arxiv.org/pdf/2611.40585
- HTML full text: https://arxiv.org/html/2611.40585
