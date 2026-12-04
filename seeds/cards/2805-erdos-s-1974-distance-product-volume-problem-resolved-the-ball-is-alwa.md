---
title: "Erdős's 1974 distance-product volume problem resolved: the ball is always the unique maximizer in d ≥ 2"
authors:
  - "Dave Goel"
year: 2026
venue: "arXiv preprint (math.CA, math.MG)"
arxiv: "2612.02528"
doi: null
source: "https://arxiv.org/abs/2612.02528"
version_reviewed: "v1 (abstract, introduction, results table, AI statement)"
topics:
  - "erdos-problems"
  - "extremal-geometry"
  - "polya-lemniscate"
  - "stability"
  - "lean-formalization"
  - "ai-assisted-math"
seed_rank: 2805
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Erdős's 1974 distance-product volume problem resolved"
    url: "https://arxiv.org/abs/2612.02528"
    year: 2026
    arxiv: "2612.02528"
    doi: null
see: []
---

# Erdős's 1974 distance-product volume problem resolved: the ball is always the unique maximizer in d ≥ 2

## One-sentence takeaway

Take n marked points in R^d and the region where the product of the distances to them is at most one. Its volume never exceeds that of the unit ball, in every dimension d ≥ 3 and for every n, and equality holds only when all the marks sit at one point. This settles a 1974 Erdős question and shows that a two-point "counterexample" quoted since 1976 never existed.

## Why it's lovely

In the plane this is Pólya's 1928 lemniscate theorem. The set |p(z)| ≤ 1 for a monic polynomial has area at most π. Erdős asked whether the same holds in space, and the problem sat on the Hayman–Lingham list (Problem 4.23, 2018) as open. Along the way a folklore counterexample circulated: Erdős wrote in 1976 that Piranian had two points in R³ beating the ball, and the claim was repeated in 2018 and again in 2026. The paper shows that no such pair exists. It's a satisfying ending. A ghost counterexample is laid to rest, and the most symmetric answer wins in every dimension. It also proves a sharp stability statement: a near-maximal set in R³ still contains a ball of radius 1 − D − o(D). The Broadside bridge is loose. These are sublevel sets of a product of distance fields, the multiplicative cousin of the SDF unions Anoptic already uses, and the result says that clustering the sources always maximizes the enclosed volume.

## Key ideas

- **Theorem 1.1.** For d ≥ 3, n ≥ 1 and positive weights, the volume of {x : Π|x − a_i|^{w_i} ≤ 1} (weights normalized) is at most ω_d, with equality iff all a_i coincide. Erdős's problem is the equal-weight case.
- **Ghost counterexample.** Any two distinct marks in R³ give volume strictly less than 4π/3, which refutes the Piranian claim as reported by Erdős (1976), Hayman–Lingham (2018) and a 2026 survey.
- **Stability (d = 3).** A volume shortfall of a fraction D forces an inscribed ball of radius at least 1 − D − o(D), uniformly in n, the weights and the positions. The coefficient 1 is sharp.
- **Formal check.** Theorems 1.1 and 2.1 are proved in Lean 4 from the three standard axioms plus cited results, and checked with lake comparator. An expanded version with further results is linked from the paper.

## Caveats

This is a single-author v1, and the author states that the work "was done overwhelmingly by AI models", steered in dialogue with Gemini, Claude and ChatGPT. The Lean check covers the main theorems but takes some literature results as given. I read the abstract, introduction, results table and AI statement, not the proofs.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.02528
- PDF: https://arxiv.org/pdf/2612.02528
