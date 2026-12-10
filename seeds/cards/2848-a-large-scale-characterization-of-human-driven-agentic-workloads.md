---
title: "A Large-Scale Characterization of Human-Driven Agentic Workloads"
authors:
  - "William Nixon"
  - "Muxin Tian"
  - "Yunjia Zheng"
  - "Haryadi S. Gunawi"
  - "Juncheng Yang"
year: 2026
venue: "arXiv preprint, cs.NI (cross-listed cs.AI), v1; first announced in the Wed 9 Dec 2026 listing (the PDF stamp reads 20 Nov 2026; the PDF title is 'From Requests to Sessions: A Large-Scale Characterization of Human-Driven Agentic Workloads')"
arxiv: "2612.11778"
doi: null
source: "https://arxiv.org/abs/2612.11778"
version_reviewed: "arXiv v1 PDF read 2026-12-10: abstract, introduction and findings list, dataset and methodology (3, Tables 1 and 3), sessions (4.1–4.3, Figures 2–4), tools (5.1, Table 5), prefix reuse (6: inter-request gaps, context mutations, retention versus storage; Findings 5–7), benchmark versus human-driven comparison (Finding 8), limitations and conclusion. Figure-only numbers and Table 7's per-cause columns were not transcribed"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
  - "kv-serving"
  - "workload-characterization"
  - "agent-harness-runtime"
  - "model-vs-harness"
seed_rank: 2848
seed_batch: "frontier-2026-12-10"
reviewed: "2026-12-10"
pool: "agents"
relevance_score: 9
lineage: agent-session-kv-scheduling
cites:
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: null
  - title: "SGLang: Efficient Execution of Structured Language Model Programs"
    url: "https://arxiv.org/abs/2312.07104"
    year: 2023
    arxiv: "2312.07104"
    doi: null
  - title: "KVFlow: Efficient Prefix Caching for Accelerating LLM-Based Multi-Agent Workflows"
    url: "https://arxiv.org/abs/2507.07400"
    year: 2025
    arxiv: "2507.07400"
    doi: null
  - title: "Cost-Efficient Large Language Model Serving for Multi-turn Conversations with CachedAttention"
    url: "https://arxiv.org/abs/2403.19708"
    year: 2024
    arxiv: "2403.19708"
    doi: null
  - title: "From LLM Inference to Agentic Workloads: Characterization and Implications for Serving Systems"
    url: "https://arxiv.org/abs/2608.15127"
    year: 2026
    arxiv: "2608.15127"
    doi: null
  - title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
    url: "https://arxiv.org/abs/2310.06770"
    year: 2023
    arxiv: "2310.06770"
    doi: null
see:
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "176-kvflow-efficient-prefix-caching-for-accelerating-llm-based-m"
  - "187-cost-efficient-large-language-model-serving-for-multi-turn-c"
  - "1081-from-llm-inference-to-agentic-workloads"
  - "084-swe-bench-can-language-models-resolve-real-world-github-issu"
---

# A Large-Scale Characterization of Human-Driven Agentic Workloads

## One-sentence takeaway

A 3.7-month provider-side trace of human-driven coding-agent traffic (FreeInference: 12,002 sessions, about 1.19M requests, 209.2B input tokens of which 197.1B were cached, 13 harnesses) shows that agent sessions are long-lived bursts of LLM–tool loops separated by long user idle gaps. Cached prefix reads dominate tokens and cost. Prefix reuse is lost mainly to user idle time and to harness context mutations. A 15-minute KV retention captures most practical reuse, while capturing nearly all of it takes about a day and 25.6× the storage.

## Why it matters here

This is the production-trace counterpart to 2831 (Residency Is Not Enough). 2831 measured where agent prompts lose the prefix cache and built a serving-side fix. This paper measures the same losses across 13 real harnesses and many users, then turns them into retention and harness-design rules. Three points carry over to Broadside's agent harness and serving notes. **The session is the unit of KV management.** **Harnesses should keep prefixes byte-stable** (volatile state late, deterministic serialization, batched mutations). **SWE-bench replays understate retention needs** by orders of magnitude, so a serving evaluation built only on benchmark replays will pick the wrong TTL. It also sets cost expectations: on these sessions, cache-read pricing, not prefill, is the main line item. The links to 2831, 2832 and the `agent-session-kv-scheduling` thread are this card's reading. The paper cites KVFlow (176), CachedAttention (187) and 1081, but not 2831.

## Key ideas

- **Trace.** FreeInference is a public LLM inference service: 12 models, local and remote, more than 3M requests and 500B tokens per month, data used only from users who consented. The coding-agent slice has 12,002 sessions, 1,186,582 requests, 1,213,347 tool calls, 552.5M output tokens and 13 harnesses (Hermes, Pi, OpenCode, Kilo, Codex, Oh-My-Pi, Claude Code, Copilot, Zcode, OpenClaw, Cline, Zoo, OpenHands), plus one SWE-bench replay kept for comparison. Sessions are reconstructed by replaying LLM outputs, because most harnesses expose no session id.
- **Shape.** A median session has 4 user steps but 36 tool steps and 42 LLM steps. The median user turn lasts about a minute and the median session about 30 minutes; the longest 10% of sessions exceed 7.7 hours. The median request carries about 129K input tokens, of which only about 500 are uncached, and outputs are about 200 tokens. Cached input is 97.4% of all tokens and 72.9% of API cost at the paper's example prices.
- **Where time goes.** On average, session time is 50.3% user idle, 21.7% tool execution, 18.1% decode and 9.9% prefill. For externally routed models, median TTFT is about 4 s, mostly serving overhead, because pure prefill of fewer than 1K uncached tokens takes under 0.1 s. In the what-if analysis, doubling tool throughput gives 1.38×, against 1.09× for doubling prefill and 1.16× for doubling decode.
- **What breaks reuse.** The hit ratio stays high when requests arrive within a minute. It is around 58% at 15–30 minute gaps and 18% beyond an hour, and provider retention ranges from minutes to over an hour. After ordinary tool calls the mean hit ratio is 97.5%; after user idle gaps it falls to about 84%. **Context mutations** are only 4.0% of requests but occur in 56% of sessions, and with infinite retention they cause 62% of newly prefilled tokens. User steps are 6.4% of all steps but 35.4% of mutated steps. Yet removing context-reducing mutations does not generally help: under 15-minute retention it can raise prefill and API cost by up to 10%.
- **Retention rule.** About 15 minutes of retention captures much of the available reuse at low provider storage cost. Reaching nearly all of it takes about a day and costs 25.6× the storage overhead. Dead blocks from mutations and finished sessions inflate storage. The paper proposes harness lifecycle hints (mutation, pause, resume, end) so that servers can reclaim, offload or prefetch.
- **Benchmarks mislead.** Compared with human-driven sessions, SWE-bench replay sessions are 9.4× shorter and have 5.1× smaller context: the median request is 25K input tokens against 129K. They need only about 5 minutes of retention for ideal reuse, against about a day in production, and they contain no context mutations. Even with a 15-minute TTL, human-driven prefill stays 61% above the floor.

## Caveats

This is a provider-side view of one free public service whose users are not constrained. Tool latency is inferred at the server and is affected by users' devices. Sessions are reconstructed rather than given, and the authors say the results may not generalize to more controlled services. API cost shares depend on one example price card that the paper chose. Many numbers are read from CDFs and are approximate medians. Model and provider effects on retention are observational. The trace covers what users happened to run between the harness versions and models of that period, so harness-level comparisons are not controlled experiments.

## Links

- arXiv: https://arxiv.org/abs/2612.11778
- PDF: https://arxiv.org/pdf/2612.11778
- Trace and analysis pipeline: https://github.com/HarvardMadSys/freeinference_agentic_trace
