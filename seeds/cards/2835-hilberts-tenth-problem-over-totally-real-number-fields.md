---
title: "Hilbert's tenth problem over totally real number fields"
authors:
  - "Ashay Burungale"
  - "Manjul Bhargava"
year: 2026
venue: "arXiv preprint (math.NT)"
arxiv: "2612.08971"
doi: null
source: "https://arxiv.org/abs/2612.08971"
version_reviewed: "v1, 5 Dec 2026 (abstract, §1 introduction and proof outline, §1.3 relation to other work, references)"
topics:
  - "hilberts-tenth-problem"
  - "diophantine-definability"
  - "undecidability"
  - "elliptic-curves"
  - "complex-multiplication"
  - "shimura-curves"
  - "number-theory"
seed_rank: 2835
seed_batch: "curiosity-2026-12-09"
reviewed: "2026-12-09"
pool: "maths-foundations"
relevance_score: 8
lineage: arithmetic-geometry
cites:
  - title: "Hilbert's tenth problem over totally real number fields"
    url: "https://arxiv.org/abs/2612.08971"
    year: 2026
    arxiv: "2612.08971"
    doi: null
  - title: "A Diophantine definition of Z in Q"
    url: "https://arxiv.org/abs/2611.16130"
    year: 2026
    arxiv: "2611.16130"
    doi: null
  - title: "Rank stability in quadratic extensions and Hilbert's tenth problem for the ring of integers of a number field"
    url: "https://arxiv.org/abs/2501.18774"
    year: 2026
    arxiv: "2501.18774"
    doi: "10.1007/s00222-025-01392-3"
  - title: "Hilbert's tenth problem via additive combinatorics"
    url: "https://doi.org/10.1090/jams/1081"
    year: 2027
    arxiv: null
    doi: "10.1090/jams/1081"
see: ["1199-rank-stability-in-quadratic-extensions-and-hilbert-s-tenth-pro"]
---

# Hilbert's tenth problem over totally real number fields

## One-sentence takeaway

In every totally real number field K the integers are Diophantine, cut out by a single integer polynomial of total degree at most four, so no algorithm decides solvability of polynomial equations over K or over any subring of K containing 1; assuming abc over K, the same holds for every number field.

## Why it's lovely

Hilbert's tenth problem over ℤ fell in 1970 (Davis–Putnam–Robinson–Matiyasevich), and the version over the rational numbers was the famous holdout. The authors cite their own November paper (arXiv 2611.16130) as already proving that ℤ is Diophantine in ℚ. This paper extends the method to every totally real field and, conditionally on abc, to all number fields. The construction is a small zoo of number theory pulling one lever. Integers live as multiples of a point on a CM elliptic curve y² = x³ + a², where the group law gives addition. Cubic twists and a neat identity, (1 − ξ)(1 − π) + (1 − ξ⁻¹)(1 − ξπ) = 3, give residue-field tests for squaring. A height bound comes from Hilbert modularity via quaternionic abelian surfaces in Jacobians of Shimura curves. And 2uv = (u + v)² − u² − v² turns squaring into multiplication. There is no deep Broadside bridge. The honest link is that "degree four already suffices for undecidability" is a sharp reminder of how little algebra it takes before a constraint solver over a field can't be complete.

## Key ideas

- **Theorem A.** For any totally real K, ℤ is a Diophantine subset of K. Corollary 1.1: one polynomial F_K ∈ ℤ[X, W₁..W_m] of total degree ≤ 4 works for every subring R ⊆ K containing 1 (O_K, S-integers, K itself). Solvability of degree-≤4 polynomials in at most N_K variables is undecidable over each R, and Diophantine subsets of Kʳ are exactly the recursively enumerable ones.
- **Model.** Over a quadratic extension M of K(ζ₃), a fixed multiple Γ of E_a(M) is a free ℤ[ζ₃]-module of rank one, and [n]P₀ represents n. Squaring of indices is defined by local congruences at "contact primes".
- **Heights.** For totally real K of degree > 1, h(T) ≪ D_Θ(T)²⁴ for a suitable set Θ of five rational values. The proof attaches a quaternionic abelian surface via a degree-six map to the Atkin–Lehner quotient of the discriminant-6 Shimura curve, then uses modularity lifting (Gee) to realize it in a Shimura-curve Jacobian.
- **Context (§1.3).** Denef did totally real rings of integers in 1980. Koymans–Pagano and Alpöge–Bhargava–Ho–Shnidman settled O_K for all number fields. Sun proved the fields ℚ(√2), ℚ(√3), ℚ(√6). This paper moves from rings of integers to the fields themselves.

## Caveats

This is a v1 preprint, not refereed, and it depends on the authors' ℚ paper (2611.16130), which I did not read. The general number-field case is conditional on abc over K. The paper does not write out the defining equations or bound their number of variables. I read the abstract, the introduction and proof outline, and the related-work section, not §§2–4 or the appendix. The Broadside bridge is my framing, not the authors'.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.08971
- PDF: https://arxiv.org/pdf/2612.08971
- Companion over ℚ: https://arxiv.org/abs/2611.16130
