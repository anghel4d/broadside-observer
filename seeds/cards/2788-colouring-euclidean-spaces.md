---
title: "Colouring Euclidean spaces"
authors:
  - "James Davies"
year: 2026
venue: "arXiv preprint (math.CO, math.MG)"
arxiv: "2612.00608"
doi: null
source: "https://arxiv.org/abs/2612.00608"
version_reviewed: "v1"
topics:
  - "chromatic-number-of-space"
  - "unit-distance-graphs"
  - "probabilistic-method"
  - "hadwiger-nelson"
  - "ai-assisted-math"
seed_rank: 2788
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "Colouring Euclidean spaces"
    url: "https://arxiv.org/abs/2612.00608"
    year: 2026
    arxiv: "2612.00608"
    doi: null
  - title: "An upper bound of (3√3/2 + o(1))^d for the chromatic number of Euclidean space (Hoffman, Zenodo)"
    url: "https://doi.org/10.5281/zenodo.22838283"
    year: 2026
    arxiv: null
    doi: "10.5281/zenodo.22838283"
  - title: "Measurable obstructions for unmeasurable colourings (Davies)"
    url: "https://arxiv.org/abs/2610.12301"
    year: 2026
    arxiv: "2610.12301"
    doi: null
see:
  - "2014-the-euclidean-plane-cannot-be-colored-with-five-colors"
  - "2713-449-vertex-5-chromatic-unit-distance-graph"
---

# Colouring Euclidean spaces

## One-sentence takeaway

A three-page probabilistic argument shows χ(R^d) ≤ 41 d log d · (3√3/2)^d, with 3√3/2 ≈ 2.598. This beats the base 3 that had stood since Larman–Rogers (1972), and the same lemma gives unit-distance-avoiding sets of density at least ¼ (2/(3√3))^d.

## Why it's lovely

The whole proof fits on a napkin. Drop random balls of radius 1/2, periodically, on the torus R^d/2Z^d. For every pair of centres, cut both balls back to their own side of the perpendicular bisector, with a margin of 1/2. Distances inside a piece are below 1 and distances between pieces exceed 1, so the union avoids distance 1. One line of algebra (completing the square to get 27/16) shows any centre that can trim a point a + x lies in a ball of radius 3√3/4 around a + 3x/2. That one constant becomes the new exponential base. Cover R^d with about 41 d log d random translates of this set, colour each point by the first translate containing it, and you're done. It's lovely because it shaves a 54-year-old base with nothing but union bounds. The higher-dimensional sibling of the plane-colouring cards (2014, 2713) gets a clean probabilistic answer while the plane itself stays stubborn. For Broadside it's also a neat Voronoi-with-margins construction, the same "trim along bisectors" move as in blue-noise and Poisson-disk sampling. That bridge is mine.

## Key ideas

- **Theorem 1.** For d ≥ 2, χ(R^d) ≤ 41 d log d · (3√3/2)^d and m₁(R^d) ≥ ¼ (2/(3√3))^d.
- **Lemma 2.** There is an open, 2Z^d-periodic, unit-distance-avoiding set A whose ε-interior has density ≥ ¼ (2/(3√3))^d ((1−2ε)/(1+2ε))^d. It's built from N = ⌈2^{d−1}/W⌉ random centres, with W = v_d R^d and R = (1+2ε)·3√3/4.
- **Covering step.** Take ε = 1/(8d) and cover R^d mod 2Z^d by (8d²)^d ε-balls. By the union bound, k ≤ 41 d log d random translates suffice. The colouring is "first translate containing the point".
- **Context.** The lower bound now stands at χ(R^d) ≥ (2 + o(1))^d (Davies, via χ ≥ 1/m₁ for d ≥ 4), so the exponential base is pinned between 2 and 2.598. Erdős asked whether lim χ(R^d)^{1/d} exists.

## Caveats

There's a priority note: Hoffman's Zenodo preprint reached the same base first, and the paper acknowledges this. The AI statement says the initial proof was found by ChatGPT 6.1 Sol, that "none of the original proof ideas are due to the author", and that the author simplified the proof and used the model for an early draft of Section 2. Constants are not optimised. I read the full paper (4 pages).

## Links

- arXiv abstract: https://arxiv.org/abs/2612.00608
- PDF: https://arxiv.org/pdf/2612.00608
- Hoffman (Zenodo): https://doi.org/10.5281/zenodo.22838283
