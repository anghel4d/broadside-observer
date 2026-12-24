---
title: "Euclidean Minimum Spanning Trees in Three Dimensions in Near-Linear Time"
authors:
  - "Kangke Cheng"
  - "Guanlin Mo"
  - "Hu Ding"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.39536"
doi: null
source: "https://arxiv.org/abs/2612.39536"
version_reviewed: "arXiv v1 PDF. Abstract, introduction and theorem statements"
topics:
  - "computational-geometry"
  - "minimum-spanning-tree"
  - "clustering"
  - "las-vegas-algorithms"
seed_rank: 2962
seed_batch: "curiosity-2026-12-25"
reviewed: "2026-12-24"
pool: "maths-foundations"
relevance_score: 8
---

# Euclidean Minimum Spanning Trees in Three Dimensions in Near-Linear Time

## One-sentence takeaway

An exact Euclidean minimum spanning tree of n points in 3D can be computed in O(n log^25 n) expected time, breaking the n^(4/3) exponent that had stood since 1991.

## Why it matters here

The same theorem gives near-linear exact single-linkage clustering and DBSCAN (constant MinPts) in 3D, shapes an RTS or a simulation might ask for. The value today is the idea, not an implementation.

## Key ideas

- Running time is governed by the size of 'markings', and the paper shows markings are small.
- Answers Problem 5 of The Open Problems Project for d = 3, up to polylogarithmic factors.
- A side result: only O(n log^20 n) red-blue pairs can sit at the minimum red-blue distance in 3D, against a previous O(n^(4/3)).
- The authors say ChatGPT provided ideas for parts of the proofs and helped prepare the manuscript.

## Caveats

- arXiv v1, a long proof, not peer reviewed.
- log^25 makes this theoretical; practical EMST codes are already fast on typical data.
- The construction is specific to three dimensions.
- Randomised (Las Vegas), real-RAM model.

## Links

- Abstract: https://arxiv.org/abs/2612.39536
- PDF: https://arxiv.org/pdf/2612.39536
