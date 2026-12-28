---
title: "The Exact Minimum Distance of the Two-Dimensional Sobol' Sequence"
authors:
  - "Tianyu Huang"
year: 2026
venue: "arXiv preprint (cs.CG, math.CO)"
arxiv: "2612.40175"
doi: null
source: "https://arxiv.org/abs/2612.40175"
version_reviewed: "arXiv v1 PDF (10 pages): abstract, introduction, Theorems 1.1-1.3 and Table 1"
topics:
  - "quasi-monte-carlo"
  - "sobol-sequence"
  - "sampling"
  - "separation-radius"
  - "pascal-matrix-mod-2"
seed_rank: 2984
seed_batch: "curiosity-2026-12-29"
reviewed: "2026-12-29"
pool: "graphics"
relevance_score: 8
---

# The Exact Minimum Distance of the Two-Dimensional Sobol' Sequence

## One-sentence takeaway
For every prefix length N ≥ 2, the paper gives the exact max-norm minimum distance between the first N points of the 2D Sobol' sequence (radical-inverse order). It proves the sharp bounds ½N⁻¹ < d(N) < 2^{1/4}N^{-3/4} and settles Suzuki's conjecture on exactly where the distance drops.

## Why it's lovely
The 2D Sobol' sequence is just the binary radical inverse paired with Pascal's triangle mod 2. Its whole clumping history fits in one five-line table of ranges, with closed-form values made of powers of two. For Anoptic this is the sampler behind QMC antialiasing, shadow and GI sample patterns. It says exactly how close two of the first N samples can get, so progressive renderers that stop at a non-power-of-two count know what they lose. It also shows the order matters: at N = 10 the minimum distance is 1/16 in radical-inverse order and 1/8 in Gray-code order.

## Key ideas
- Sobol' 2D: x_n = (φ(n), φ(P_m n)), with P_m Pascal's matrix mod 2 and φ the binary digit reflection. The prefix does not depend on m.
- Four families of "candidate" pairs (i)–(iv), indexed by powers of two V = 2^v and W = 2^w, are exactly the pairs where d drops (Theorem 1.1, Suzuki's conjecture).
- Theorem 1.2: every N ≥ 2 lies in exactly one range of Table 1, and d(N) is constant on it.
- Theorem 1.3: both constants are best possible (lim sup N^{3/4}ρ = 2^{-3/4}, lim inf Nρ = ¼). The prefix never reaches the ideal N^{-1/2} separation rate.
- Implementations that use Gray-code order get the same point sets at N = 2^m but different minimum distances in between.

## Caveats
- Two dimensions and the maximum norm only. Euclidean results (Goda) and higher-dimensional Sobol' behave differently.
- Minimum distance is a quasi-uniformity measure, not discrepancy. Integration error depends mostly on discrepancy, so this does not rank samplers by itself.
- The proof covers unscrambled Sobol'. Owen-scrambled or randomly shifted variants used in production renderers are not covered.
- New v1 preprint, single author, not yet refereed.

## Links
- arXiv abstract: https://arxiv.org/abs/2612.40175
- PDF: https://arxiv.org/pdf/2612.40175
