---
title: "FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search"
authors:
  - "Kejing Lu"
  - "Yusuke Matsui"
  - "Yoshiharu Ishikawa"
  - "Chuan Xiao"
  - "Jianbin Qin"
year: 2026
venue: "arXiv:2612.28755 [cs.DC], December 2026"
arxiv: "2612.28755"
doi: null
source: "https://arxiv.org/abs/2612.28755"
version_reviewed: "arXiv:2612.28755v1 (17 Dec 2026), full PDF read"
topics:
  - "gpu-compute"
  - "graph-search"
  - "anns"
  - "warp-sharding"
  - "cuda"
  - "parallel-frontiers"
seed_rank: 2922
seed_batch: "craft-2026-12-19"
reviewed: "2026-12-19"
pool: "systems"
relevance_score: 7
lineage: gpu-job-queues
cites:
  - title: "CAGRA: Highly parallel graph construction and approximate nearest neighbor search for GPUs"
    url: "https://arxiv.org/abs/2308.15136"
    year: 2024
    arxiv: "2308.15136"
    doi: "10.1109/ICDE60146.2024.00323"
  - title: "Probabilistic kernel function for fast angle testing"
    url: null
    year: 2026
    arxiv: null
    doi: null
see:
  - "1655-scalable-concurrent-queues-for-gpu"
  - "1459-whippletree-task-based-scheduling-of-dynamic-workloads-on-the-gpu"
  - "2561-efficient-incoherent-ray-traversal-on-gpus-through-compressed-wide-bvhs"
  - "2847-scan-primitives-for-gpu-computing"
---

# FlowShard: Breaking Serialization Bottlenecks in GPU Graph-Based Search

## One-sentence takeaway

FlowShard eliminates the two non-compute serialization bottlenecks in GPU graph-based nearest-neighbor search—query-local visited-set claiming and centralized ordered-frontier updates—by running warp-parallel admission filtering before visited claiming and decomposing the priority frontier into independent warp-sharded, lane-owned micro-frontiers, delivering 1.9×–2.9× geometric-mean QPS (up to 6.6×) over cuVS CAGRA and Jasper on Blackwell.

## Why it matters here

Irregular graph traversal on GPUs—whether nearest-neighbor search, spatial-graph pathfinding, or dynamic BVH/visibility frontiers in Anoptic—usually stalls not on ALU math but on shared-state contention: every expanded neighbor hammers a visited table and fights over a single sorted priority queue. FlowShard's CTA-local warp-sharded candidate-flow architecture is a clean blueprint for fixing both: filter candidates in warp-parallel *before* touching the visited table, stripe survivors across destination warp shards to balance expensive exact evaluation, and replace the centralized priority queue with tiny shard/lane-owned micro-frontiers that only synchronize at epoch boundaries for compaction, refill, and final top-k merge.

## Key ideas

- **Diagnosis of non-distance bottlenecks.** At high recall, accelerating dot products leaves two serial bottlenecks untouched: (1) visited-claim serialization (every raw neighbor queries/claims shared visited state) and (2) centralized ordered-frontier insertion (a single sorted frontier per query CTA remains a severe limiter even after candidate reduction).
- **Flow control before visited claiming.** Each active warp shard expands one shard-local frontier head, scans its outgoing neighbor block, and runs a cheap warp-parallel admission test (default: Probabilistic Kernel Function [PKF] projection codes; also tested with RaBitQ sign codes) *before* claiming visited state. Rejected candidates never touch the visited table or exact-distance math.
- **CTA-wide compaction and striped routing.** Only flow-control survivors claim visited state, are compacted across the CTA, and are striped evenly across destination warp shards for balanced FP32 exact-distance evaluation.
- **Lane-owned micro-frontiers.** Retained candidates insert into short, independent micro-frontiers owned by individual warp shards/lanes rather than a centralized CTA priority queue. CTA-wide coordination is confined to compaction, routed-work handoff, epoch activity detection, active-window refill from deferred windows, and final top-k merge.
- **Measured throughput and efficiency.** Across eight datasets (including DBpedia-1536/3072, GIST, GloVe, Tiny5M, MSMARCO, AmazonBooks, DEEP100M) on an NVIDIA RTX PRO 6000 Blackwell (96 GB), FlowShard (PKF) achieves geometric-mean QPS speedups over the better of cuVS CAGRA (26.6) and Jasper of 1.9× (k=10) and 2.8× (k=100) at 0.95 recall, 2.7× for both at 0.98 recall (max 6.6×), and 2.9× at 0.99 recall, plus 1.3×–5.2× higher QPS/watt near 0.98 recall. On A100 (80 GB), k=100 geometric-mean speedups are 2.2×, 2.3×, and 2.5× at 0.90, 0.95, and 0.98 recall. Index build time is 1.1× CAGRA's.

## Caveats

The admission metadata (projection codes and correction terms) increases resident GPU memory: on DEEP100M, FlowShard had to drop graph degree from 64 to 32 and still used 85.7 GiB (default L=16) vs. CAGRA's 60.3 GiB on Blackwell; under the tighter 80 GB A100 cap (L=8, 73.6 GiB), throughput dropped to 0.8× CAGRA at 0.98 recall. At small search budgets / low recall (e.g., k=10 on GIST at 0.66–0.72 / 0.87–0.89 or DEEP100M at 0.81–0.85), flow-control and routing overhead can lose to Jasper. Evaluation is CUDA-only (Blackwell and Ampere via NVRTC) and focuses on static in-GPU-memory FP32 ANNS graphs rather than dynamic updates.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.28755
- PDF: https://arxiv.org/pdf/2612.28755.pdf
