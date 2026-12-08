---
title: "Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover"
authors:
  - "Abhishek Malvankar"
  - "Paul Castro"
year: 2026
venue: "arXiv preprint, cs.ET, v1 7 Dec 2026"
arxiv: "2612.11419"
doi: null
source: "https://arxiv.org/abs/2612.11419"
version_reviewed: "arXiv v1, submitted 7 Dec 2026; abstract, measurement study, harness survey, live SWE-bench run, ThunderAgent replay and threats to validity read 2026-12-08"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "kv-serving"
  - "agent-harness-runtime"
  - "model-vs-harness"
seed_rank: 2831
seed_batch: "frontier-2026-12-08"
reviewed: "2026-12-08"
pool: "agents"
relevance_score: 9
lineage: agent-session-kv-scheduling
cites:
  - title: "Efficient memory management for large language model serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: null
  - title: "KVFlow: Efficient prefix caching for accelerating LLM-based multi-agent workflows"
    url: "https://arxiv.org/abs/2507.07400"
    year: 2025
    arxiv: "2507.07400"
    doi: null
  - title: "ThunderAgent: A simple, fast and program-aware agentic inference system"
    url: "https://arxiv.org/abs/2602.13692"
    year: 2026
    arxiv: "2602.13692"
    doi: null
  - title: "Continuum: Efficient and robust multi-turn LLM agent scheduling with KV cache time-to-live"
    url: "https://arxiv.org/abs/2511.02230"
    year: 2025
    arxiv: "2511.02230"
    doi: null
see:
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "176-kvflow-efficient-prefix-caching-for-accelerating-llm-based-m"
---

# Residency Is Not Enough: Where Agent Prompts Lose the Prefix Cache, and What the Serving Layer Can Recover

## One-sentence takeaway

Agent prompts lose prefix-cache reuse in two separate ways, rewrites (the harness edits text it sent earlier, e.g. tool-output elision or tool shortlisting) and eviction, and a serving-layer "history stabilizer" that batches an agent's rewrites without changing the agent cuts computed prefill per call by 40% on 100 live SWE-bench Verified tasks (3,010 → 1,794 tokens) with task success equivalent to the sliding-elision baseline within ±4.6 points.

## Why it matters here

This is the measurement paper for the prefix-cache side of agentic serving: it separates "the KV was not resident" from "the prompt no longer starts with the same bytes", and shows that residency schedulers (ThunderAgent, Continuum, KVFlow 176) only fix the first. Production Claude Code traffic (AgentX, 393 sessions) is almost append-only, so on real traffic the losses come from specific harness behaviours rather than from agents in general. That gives a concrete harness-side contract (append-only history, batched elision, stable tool lists and tool-schema key order) and shows a serving-layer plugin can enforce part of it when the harness does not. It sits next to 1772 (UNISON session KV residency) and 2702 (agentic KV on NVMe), both about keeping session KV around, and complements the reproducibility cards 1641 and 2704: byte-stable prefixes are also what make cache state a controlled variable. These bridges are this card's reading.

## Key ideas

- **Two losses, different cures.** A rewrite breaks reuse even with an unlimited cache; eviction dominates when the cache is no larger than one node's memory. Replaying all 393 AgentX sessions into one shared simulated LRU cache, a 4M-token capacity drops the hit rate from 98% to 59%, and 96% of that concurrent miss is eviction. Under an unbounded per-session cache, AgentX misses only 1.2% of main-agent and 3.9% of sub-agent prompt tokens.
- **Production traffic is almost append-only.** Against the previous request of the same stream: AgentX main agents (56,798 requests) 97.5% exact-prefix reuse, 8.7% of requests rewrite, 1.8% of prefill recomputed; AgentX sub-agents (42,029) 88.9% / 26.0% / 9.1%. Exgentic, four harnesses (205,052): 95.8–97.0% reuse. The Exgentic tool-shortlisting harness (15,033), which re-selects about 30 of 468 tools before each call, 71.5% reuse, 32.1% rewrite, 27.4% recompute.
- **Harness survey.** Of 19 harnesses, none elides old tool output on every turn by default; five rewrite it in batches at a threshold (Gemini CLI, Qwen Code, deepagents, Kilo Code, Claude Code); 16 of 19 compact the whole history at a threshold. Only SWE-agent exposes agent-side batching of a sliding policy, as an opt-in option. Layers between harness and engine can also break reuse: a router stage that re-encodes the request body can reorder tool-schema keys, and llm-d's routing components did this.
- **History stabilizer.** An llm-d router plugin (also a gateway) that defers an agent's elisions and applies them in batches, without modifying the agent. On 5,997 real SWE-agent sessions, sliding elision lowers the hit rate from 95.2% to 70.0%; the stabilizer (k=5) lifts it to 81.5%, agent-side batching reaches 87.9% (k=5) / 90.7% (k=10). OpenHands (3,877): 94.7% → 40.3% sliding, stabilizer 61.4%, batched 65.7% / 77.0%.
- **Live evaluation.** SWE-bench Verified, SWE-agent v1.1.0, Qwen3-30B-A3B, 100 tasks, 75 model calls per task: mean resolve 15.5% sliding baseline (4 runs), 15.0% stabilizer (3 runs), 17.3% agent-side polling=5 (3 runs). Stabilizer minus baseline −0.5 points [−5.3, +4.3]; TOST equivalence within ±4.6 points. Computed prefill per call 3,010 → 1,794 tokens (stabilizer), 953 (polling). Total model time does not fall (7,763 vs 7,828 s per run) because decoding dominates; polling cuts it 17%.
- **With a residency scheduler.** ThunderAgent replay, 96 SWE-agent sessions, 1,729 turns, 32 concurrent, one H100, 8 GiB KV: ThunderAgent lifts untrimmed prompts from 34% to 86% hit rate but reaches only 56% with elision. Adding the stabilizer then cuts prefill per turn by 38% (2,277 → 1,415 tokens), recovering 63% of the gap to untrimmed prompts. Together they cut prefill 52% vs elision sent directly, against 23% for the scheduler alone and 7% for the stabilizer alone.

## Caveats

Sliding elision is opt-in in current releases; threshold rewrites are the default. Trace blocks are 64 tokens or characters (vLLM uses 16), so partial-block reuse is not counted. Replays fix the agent's actions and, except the ThunderAgent tables, use unbounded caches; the node-scale Figure 2 is a simulation (approximate LRU, one best-case shared cache) whose eviction dynamics were not validated against an engine. One model per live run, and task success rules out only effects above about 5 points. No component has served production traffic; the stabilizer needs a session header, and the paper warns that privacy-eliding sessions should not send a session id, since the stabilizer resends content the agent dropped. Code "will be released".

## Links

- arXiv: https://arxiv.org/abs/2612.11419
- PDF: https://arxiv.org/pdf/2612.11419
