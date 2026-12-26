---
title: "Everett: Exact and Efficient State Restoration for Autoregressive World Models"
authors:
  - "Jinyuan Zhang"
  - "Shan Yu"
  - "Xiukun Huang"
  - "Wei Liu"
  - "Yang Wang"
  - "Kai Chen"
  - "Jiangang Kong"
  - "Wei Zhou"
  - "Yifeng Qian"
  - "Harry Xu"
  - "Junyi Shu"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.40198"
doi: null
source: "https://arxiv.org/abs/2612.40198"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, limitations of existing approaches, key insight, conclusion"
topics:
  - "world-models"
  - "rollback"
  - "state-restoration"
  - "kv-cache"
  - "game-exploration"
  - "determinism"
seed_rank: 2974
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "systems"
relevance_score: 8
---

# Everett: Exact and Efficient State Restoration for Autoregressive World Models

## One-sentence takeaway

Everett gives bitwise-exact rollback to any historical chunk boundary of an autoregressive world model, with restoration latency and per-chunk storage independent of history length, by logging one compact input tensor (a lineage anchor) per committed chunk and replaying a bounded dependency triangle.

## Why it matters here

Rollback and branching from a saved state are core to game exploration, replay and deterministic simulation. Everett's argument carries over: if restoring a state is approximate, the deviation gets attributed to the action that was tried, and a search can build on a false conclusion. It also shows a save format can be a small lineage record rather than the full materialized state.

## Key ideas

- At chunk granularity KV dependencies chain back to the root; at model-layer granularity they form a dependency triangle whose span is fixed by model depth and window size and whose base is one compact input tensor per chunk.
- On Wan-1.3B a lineage anchor takes 0.57 MiB per chunk, a 1,440x reduction from 823 MiB of materialized KV tensors.
- Intermediate hidden states are materialized adaptively across GPU memory, host memory and SSD to speed up common rewinds without weakening the worst-case bound.
- A point-and-branch API with explicit liveness control schedules deduplicated replay plans alongside forward generation on shared GPUs.
- Across game exploration, driving safety testing and robot manipulation on three model families, Everett lowers mean time to first frame by up to 11x and keeps 24-1,441x more video history restorable than the baselines.
- The paper reports that approximate restoration deviates from the original by 87-164% of the deviation a different action would cause.

## Caveats

- Restoration is exact at chunk boundaries, not at arbitrary frames.
- Replaying from anchors costs recomputation; the bound is independent of history length but depends on model depth and window size.
- Results are on the paper's world-model families and workloads.

## Links

- Abstract: https://arxiv.org/abs/2612.40198
- HTML: https://arxiv.org/html/2612.40198
- PDF: https://arxiv.org/pdf/2612.40198
