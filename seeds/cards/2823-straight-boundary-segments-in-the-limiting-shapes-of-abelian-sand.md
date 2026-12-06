---
title: "Straight boundary segments in the limiting shapes of Abelian sandpiles"
authors:
  - "Nikita Kalinin"
year: 2026
venue: "arXiv preprint (math.CO)"
arxiv: "2611.38060"
doi: null
source: "https://arxiv.org/abs/2611.38060"
version_reviewed: "v1 (abstract, introduction, Theorem 1 and the start of the proof)"
topics:
  - "abelian-sandpile"
  - "cellular-automata"
  - "limit-shapes"
  - "discrete-geometry"
  - "odometer"
seed_rank: 2823
seed_batch: "curiosity-2026-12-07"
reviewed: "2026-12-06"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Straight boundary segments in the limiting shapes of Abelian sandpiles"
    url: "https://arxiv.org/abs/2611.38060"
    year: 2026
    arxiv: "2611.38060"
    doi: null
see: ["2269-primitive-periods-in-greedy-chip-firing-games"]
---

# Straight boundary segments in the limiting shapes of Abelian sandpiles

## One-sentence takeaway

Drop n grains on a constant background h ≤ 2 in the Abelian sandpile on Z²: the rescaled toppled set has, at each of its four axis points, a straight boundary segment in every subsequential Hausdorff limit, so the limit shape cannot be a circle.

## Why it's lovely

A pile of sand obeying one local rule, "topple when you hold four grains", settles into a shape that looks round at zero background even at 262,144 grains. The paper's Figure 1 shows the shapes at h = 2, 1, 0, −1. At h = 2 the toppled set is exactly a square, and at h = 0 the axis-facing parts look nearly round. Kalinin shows the roundness is an illusion at the four axis points, where the boundary is locally a half-plane. The question dates back to the Holroyd–Levine–Mészáros–Peres–Propp–Wilson problem of whether the limit is a regular (12 − 4h)-gon, and to Pegden and Smart's explicit mention of ruling out a circular boundary. The proof is also unusually small. It uses a least-action lower bound on the odometer along the axis, ((3 − h)/2)·d², and then an integrality argument with "just two lattice steps". For Broadside this is a clean example of a local discrete rule, where the update order does not matter, producing global geometry. That is the same flavour of confluent rule system as ano's standing rules and ECS update rules.

## Key ideas

- **Setup.** h grains on every site of Z² (a deficit if h < 0) plus n added at the origin. Sites with at least four grains topple one grain to each neighbour. Stabilization is finite and independent of order for these backgrounds. The odometer u_n(x) counts topplings at x.
- **Theorem 1.** For every integer h ≤ 2, with R = max{x₁ : x ∈ K}, K agrees with the half-plane {x₁ ≤ R} in a ball around (R, 0). The same holds at (−R, 0) and (0, ±R). No convexity or regularity assumption on K is needed.
- **Proof route.** Least action makes u_n the least nonnegative integer-valued v with nδ₀ + Δv ≤ 3 − h, which gives U(R − d, 0) ≥ ((3 − h)/2)·d². A harmonic comparison then controls the negative part of the remainder. Integrality forbids certain quadratic polynomials from touching the remainder from below.
- **Context.** Shmalo's corner restriction shows that a convex polygonal limit would need more than 12 − 4h vertices, ruling out the regular polygon but not a disk, which has no corners. This paper handles the disk case.

## Caveats

This is a v1 preprint and not yet refereed. It says nothing about the full shape of the limit. The limit shape is not shown to exist uniquely and its overall form stays open. I read the abstract, the introduction, Theorem 1 and the first part of the proof (the axis lower bound), and I did not verify the later steps or the quadratic-polynomial obstruction. The bridge to ano and ECS is an analogy of mine, not something the paper claims.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.38060
- PDF: https://arxiv.org/pdf/2611.38060
