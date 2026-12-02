---
title: "A quartic lower bound for the Hilbert number"
authors:
  - "Erik Lundberg"
year: 2026
venue: "arXiv preprint (math.DS, math.CA, math.CV)"
arxiv: "2612.01169"
doi: null
source: "https://arxiv.org/abs/2612.01169"
version_reviewed: "v1"
topics:
  - "hilberts-sixteenth-problem"
  - "limit-cycles"
  - "melnikov-integral"
  - "harmonic-polynomials"
  - "blaschke-products"
  - "smale-problems"
seed_rank: 2787
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "A quartic lower bound for the Hilbert number"
    url: "https://arxiv.org/abs/2612.01169"
    year: 2026
    arxiv: "2612.01169"
    doi: null
  - title: "A power lower bound for the Hilbert numbers of planar polynomial vector fields (Liu, Qin, Sun)"
    url: "https://arxiv.org/abs/2611.37789"
    year: 2026
    arxiv: "2611.37789"
    doi: null
see:
  - "1999-hilbert-s-sixteenth-problem-uniform-bounds-for-limit-cycles"
---

# A quartic lower bound for the Hilbert number

## One-sentence takeaway

For every m ≥ 2 there is a real planar polynomial vector field of degree ≤ 12m with at least m⁴ nested hyperbolic limit cycles around its only equilibrium. So the Hilbert number satisfies liminf H(n)/n⁴ ≥ 12⁻⁴, which disproves Lloyd's conjecture H(n) = O(n³) and forces any exponent in Smale's 13th problem to be at least 4.

## Why it's lovely

For decades the record lower bounds for Hilbert's 16th problem (part two) grew like n² log n, from Christopher–Lloyd's recursive replication of cycles in four quadrants and Itenberg–Shustin's Viro patchworking. A near miss from Curiosity 2026-12-01 (Liu–Qin–Sun, 2611.37789) claimed a power bound with exponent about 2.221. This paper jumps straight to n⁴, inside a *single nest*, using classical complex analysis: the Poisson kernel, the argument principle and Blaschke products. Take circular orbits and slow the flow down on chosen arcs. The Poisson kernel then turns the Melnikov integral into the sign of a harmonic polynomial Re g evaluated at a point a(h). Choose a(h) implicitly as the root of F₀(ζ) + h F₁(ζ) built from a degree-D Blaschke product, so it winds round D times. With D = k = m², each sweep gives m⁴ sign changes, and a polynomial shear (u, v) ↦ (u, uᵐ + δv) packs it all into degree O(m). Card 1999 records the claim that H(n) is finite. Here we learn it is at least quartic. For a graphics or simulation person, the trick of "slow the particle where you want the perturbation to act" is a nice mental model for designing flows with many attractors. The bridge is mine.

## Key ideas

- **Theorem 1.** For each m ≥ 2 there is a field of degree ≤ 12m with ≥ m⁴ nested hyperbolic limit cycles surrounding its unique equilibrium.
- **Theorem 2.** Using circular ovals H = (x² + y²)/2 only, degree ≤ 8m + 3 already gives ≥ m³ nested cycles. This answers Gasull–Prohens–Torregrosa-type questions on circular period annuli.
- **Mechanism.** Integrable systems ẋ = −V H_y + εP, ẏ = V H_x + εQ have an inverse integrating factor V > 0 that sets the speed on each oval. Simple zeros of the first Melnikov integral give hyperbolic limit cycles.
- **Consequences.** Lloyd's O(n³) conjecture fails. A single nest can beat the quadratic bound suggested by De Maesschalck–Torregrosa. If Gasull's suggested H(n) = O(n⁴) holds, the exponent is sharp even for one nest.

## Caveats

This is a v1 preprint and a lower bound only. Finiteness of H(n) is a separate (OpenAI-claimed) result, card 1999. The AI statement says GPT-6 and GPT-6.2 (Astra) were used to explore examples, locate references, help develop and check arguments, and draft text, and that the author checked and rewrote all proofs. I read the abstract, the introduction, the theorem statements, the proof ideas and the proof of Theorem 1, not the lemma-level estimates.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.01169
- PDF: https://arxiv.org/pdf/2612.01169
