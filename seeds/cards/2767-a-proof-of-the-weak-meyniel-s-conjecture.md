---
title: "A proof of the weak Meyniel's Conjecture"
authors:
  - "Joshua Erde"
year: 2026
venue: "arXiv preprint (math.CO)"
arxiv: "2611.36721"
doi: null
source: "https://arxiv.org/abs/2611.36721"
version_reviewed: "v1"
topics:
  - "cops-and-robbers"
  - "pursuit-evasion"
  - "graph-theory"
  - "probabilistic-method"
  - "ai-assisted-discovery"
seed_rank: 2767
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "game-ai"
relevance_score: 8
lineage: ai-mathematical-reasoning
cites:
  - title: "A proof of the weak Meyniel's Conjecture"
    url: "https://arxiv.org/abs/2611.36721"
    year: 2026
    arxiv: "2611.36721"
    doi: null
see: []
---

# A proof of the weak Meyniel's Conjecture

## One-sentence takeaway

Every connected n-vertex graph can be policed by O(n^{3/4} ln n) cops. That is the first bound of the form n^{1−ε} on the cop number, settling the "weak" (soft) Meyniel conjecture after forty years in which nothing better than n^{1−o(1)} was known. Meyniel's own O(√n) stays open.

## Why it's lovely

The key idea is a cop who chases the robber backwards in time. Fix any probability distribution over robber walks of length about diam(G)·ln n. A single cop keeps a prediction of where the robber will be at a target time b and goes there early, at time a ≤ b. Each round it moves the target one step earlier and updates the prediction from what the robber has just done, so the robber walks forward into a cop walking back along the robber's likely path. An information-theoretic argument shows the robber can't reveal much about its future in that window. So one deterministic adaptive cop intercepts a sampled walk with probability Ω(n^{−1/2}). Stacking such cops, each removing a fixed fraction of the remaining trajectories, finishes the proof. For GRID COMMAND this is the cleanest possible statement of RTS pursuit: plan against a distribution over enemy paths, intercept in both space and time, and count how many hunters you need. The bridge is my reading, not the paper's.

## Key ideas

- **Theorem 1.1.** c(G) = O(n^{3/4} √(ln n · ln(Δ+1))) for maximum degree Δ, hence O(n^{3/4} ln n).
- **Theorem 1.2 (diameter–degree bound).** c(G) = O(D √(n ln n ln(Δ+1))). Frankl's classical trick of using n/(d+1) cops to confine the robber to a diameter-d subgraph, with d optimised, gives Theorem 1.1.
- **Corollary 1.3.** For graphs of polylogarithmic diameter, c(G) = Õ(√n), so Meyniel holds up to polylog factors. This improves results for fixed-diameter graphs and for bounded-degree expanders.
- **Random-robber reduction.** Beat any known distribution over robber walks with probability p, then cover the walk set W_T with about log|W_T|/p cops.
- **Context.** Before this, the best general bounds were n/2^{(1−o(1))√(log₂ n)} (Lu–Peng; Scott–Sudakov). Projective-plane incidence graphs show Ω(√n) is needed.

## Caveats

This is a v1 preprint, a 10-page note, unrefereed. The author declares that the original proof strategy was developed using ChatGPT and Claude, which also helped draft the paper, and that he takes full responsibility for correctness. A forty-year problem falling to a short probabilistic argument deserves expert checking before it is relied on. I read the abstract, introduction, proof sketch and theorem statements, not every estimate in Section 3.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.36721
- PDF: https://arxiv.org/pdf/2611.36721
