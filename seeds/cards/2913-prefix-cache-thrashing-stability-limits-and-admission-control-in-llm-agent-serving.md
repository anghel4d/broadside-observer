---
title: "Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving"
authors:
  - "Akshat Valse"
  - "Mahdi Samani"
  - "Ali Jannesari"
year: 2026
venue: "arXiv preprint, cs.DC / cs.LG / cs.PF, v1 (17 Dec 2026; supersedes and extends arXiv:2611.0...); Department of Computer Science, Iowa State University"
arxiv: "2612.29390"
doi: null
source: "https://arxiv.org/abs/2612.29390"
version_reviewed: "arXiv v1 PDF read 2026-12-18: abstract, 1 (introduction), 3.1-3.3 (empirical collapse, threshold localization, admission control and multi-replica cascade), 4-5 (queueing model, stability threshold, and processor-sharing cap n*), 7 (limitations), and 8 (conclusion). The 183-page technical appendices were skimmed by heading only"
topics:
  - "agentic-llm-serving"
  - "agent-tokenization-and-caching"
seed_rank: 2913
seed_batch: "frontier-2026-12-18"
reviewed: "2026-12-18"
pool: "agents"
relevance_score: 9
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
see:
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "1143-cacheroute-planned-prefix-affinity-routing-for-large-scale-ll"
  - "2898-just-redefine-the-portal-freeing-agent-context-management-from-prefix-cache-awareness"
  - "1540-tail-replay-escaping-the-curse-of-linear-attention-in-prefix-caching-f"
---

# Prefix-Cache Thrashing: Stability Limits and Admission Control in LLM Agent Serving

## One-sentence takeaway

In multi-turn LLM agent serving under FCFS scheduling and LRU prefix-cache eviction, prefix hits do not raise the system's stability threshold above its cache-disabled (all-miss) capacity: a transient surge above that rate pushes SGLang and vLLM into persistent KV-cache thrashing (0% hits, 20.8–35.4× median session latency, 9.5–25.9× uncached prefill) that cascades across replicas under load-aware routing, whereas a pool-sized per-replica concurrency cap $n^*$ eliminates collapse at all arrival rates.

## Why it matters here

Broadside's 24/7 autonomous agent loops generate exactly the multi-turn, growing-context, tool-waiting workload that relies on GPU prefix caching to stay economical. Card 2898 (PORTAL) showed how to preserve prefix hits when an agent edits its own context; this paper identifies the complementary systems cliff at the serving layer—provisioning above cache-disabled throughput without session-level admission control turns a one-minute burst or a diurnal ramp into a permanent all-miss trap, and naive load-aware escape routing spreads the trap to every replica. The operational takeaway for self-hosted or multi-agent serving is immediate: benchmark the cache-disabled rate $\lambda_{\text{ref}}$ and gate concurrent sessions per replica rather than trusting FCFS + LRU. The Broadside reading is this card's, not the paper's.

## Key ideas

- **Persistent thrashing from transient or slow surges.** On SGLang and vLLM under FCFS above the all-miss rate, a 1-minute surge of 200 sessions triggered persistent KV-cache thrashing to run end in 30/30 initial 7B/8B runs and 8/8 runs on a 48 GB A40, multiplying median session latency by 20.8–35.4× and uncached prefill tokens by 9.5–25.9×. Spreading those 200 sessions over 10 or 30 minutes still collapsed throughput (8/8 each on A100 and A40), and all 8 surge runs on 4-GPU TP4 32B lost prefix hits.
- **Exact FCFS/LRU stability theorem.** In an FCFS/LRU queueing model, the stability threshold equals the cache-disabled (all-miss) capacity regardless of how cheap a prefix hit is: below it follow-ups hit; above it hits eventually cease and queues grow linearly. Fine post-surge load cuts on default SGLang localized the empirical recovery boundary to $1.0055\times$ the all-miss rate ($[0.9709, 1.0371]$), closely matching $1.019$ from measured deep-queue service speed.
- **Admission control and mid-overload recovery.** Bounding concurrent sessions prevented thrashing via lossless queuing (30/30 runs) or shedding, and activating a mid-overload pausing cap restored prefix hits across 9/9 A100 runs, 7/7 valid runs of 8 and 8/8 on A40, and 4/4 on TP4 32B, while shedding and parking delivered higher on-time goodput. Under processor sharing in the model, a pool-sized non-pausing cap $n^*$ eliminates collapse at every arrival rate.
- **Multi-replica cascade under escape routing.** Across four A100 replicas, load-aware escape routing cascaded a 400-session surge to all 4/4 replicas (3/3 runs), inflating median latency by 13.7× and uncached prefill by 7.8× compared with per-replica session caps that preserved hits cluster-wide (3/3). In the $R$-replica model, pooled per-replica $n^*$ gating eliminates collapse at all rates.

## Caveats

- **Model–engine gap.** Real engines reuse partial prefixes, evict during decode, refresh waiting prefixes, and preempt (vLLM preempted in every collapsed surge run), none of which are modeled in full; the paper notes that under vLLM's preemption order, part of Theorem 1 can fail and decode-step memory growth is unmodeled.
- **Pool-size sensitivity.** Fine threshold localization was bracketed at a 300k-token KV pool (A100 at $1.0055\lambda_{\text{ref}}$, A40 at $0.968\lambda_{\text{ref}}$), while the native full-GPU pool remained unresolved in fine cuts and the 200k-token A40 pool was not bracketed within 0.10.
- **Goodput vs. lossless queuing.** Lossless session capping prevents cache collapse but queues excess sessions, so under sustained overload at $1.65\lambda_{\text{ref}}$ explicit shedding (~25% rejected) or session parking is still required to maximize on-time goodput.

## Links

- [arXiv abstract](https://arxiv.org/abs/2612.29390)
- [arXiv PDF](https://arxiv.org/pdf/2612.29390.pdf)
