---
title: "Every Convex Ternary Sextic Is a Sum of Squares"
authors:
  - "Yan Mao"
  - "Jie Wang"
year: 2026
venue: "arXiv preprint (math.OC), 11 Dec 2026"
arxiv: "2612.18636"
doi: null
source: "https://arxiv.org/abs/2612.18636"
version_reviewed: "v1 (11 Dec 2026): abstract, Section 1 introduction and history, acknowledgements, references"
topics:
  - "sums-of-squares"
  - "convex-forms"
  - "real-algebraic-geometry"
  - "semidefinite-programming"
  - "certificates"
seed_rank: 2889
seed_batch: "curiosity-2026-12-15"
reviewed: "2026-12-14"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "On Sum of Squares Representation of Convex Forms and Generalized Cauchy-Schwarz Inequalities"
    url: "https://arxiv.org/abs/1909.07546"
    year: 2019
    arxiv: "1909.07546"
    doi: null
  - title: "Convex Forms that are not Sums of Squares"
    url: "https://arxiv.org/abs/0910.0656"
    year: 2009
    arxiv: "0910.0656"
    doi: null
  - title: "A Convex Form That Is Not a Sum of Squares"
    url: "https://doi.org/10.1287/moor.2022.1273"
    year: 2023
    arxiv: null
    doi: "10.1287/moor.2022.1273"
see: []
---

# Every Convex Ternary Sextic Is a Sum of Squares

## One-sentence takeaway

Every convex homogeneous polynomial of degree 6 in 3 variables is a sum of squares, C₃,₆ ⊆ Σ₃,₆. With El Khadir's 2019 result for quaternary quartics, this settles both of Hilbert's minimal "nonnegative but not SOS" cases. So convexity forces an SOS certificate one step beyond Hilbert's 1888 equality regime, even for forms whose convexity has no SOS-Hessian certificate.

## Why it's lovely

Hilbert showed in 1888 that a nonnegative form is always a sum of squares only for binary forms, quadratics and ternary quartics. Ternary sextics like Motzkin's are where positivity and SOS first part ways. Parrilo asked in 2007 whether convexity is enough to close the gap. Blekherman showed it is not in high dimension, and Saunderson exhibited a convex quartic in 272 variables that is not SOS. This paper shows that in the smallest interesting case convexity does suffice. The proof runs through algebraic topology: a would-be counterexample yields a sphere map S² → S² of degree 7 (by the Eisenbud–Levine–Khimshiashvili formula). That forces a critical point, which is perturbed into a nine-point real fiber, and the Cayley–Bacharach relation on those nine points contradicts a Cauchy–Schwarz-type inequality that convexity provides.

The practical side: SOS membership is a semidefinite program, while nonnegativity is intractable. For a convex ternary sextic, a numerical SDP solver can always find a certificate. That suits ano's taste for checkable certificates over trusted solvers, and convex energy terms in Anoptic's geometry code. The bridge is mine.

## Key ideas

- **Hessian polarization identity** for sextics. Convexity gives a generalized Cauchy–Schwarz inequality for the (3,3)-polarization, sharp along every real cubic-tensor relation.
- **Dual cone.** If f is convex but not SOS, Blekherman's classification of extreme rays of Σ*₃,₆ gives a separating functional of moment rank 7 whose 3-dimensional cubic kernel is base-point-free in CP².
- **Topology.** The induced map S² → S² has degree 7, so it has a critical point. Perturbing within real cubic maps creates a negative-orientation branch and a transverse nine-point real fiber while keeping positivity and separation.
- **Contradiction.** Evaluating the functional at the nine points and applying Cayley–Bacharach violates the polarization inequality.

## Caveats

- It is a 13-page preprint and not refereed. I read the abstract, introduction and history, not the proof details.
- The authors credit GPT-6 Astra in "mathematical development and reasoning", and both GPT-6 Astra and Gemini 4 Neon in drafting.
- The question for general (n, 2d) stays open between this small case and Blekherman's asymptotic counterexamples.

## Links

- arXiv: https://arxiv.org/abs/2612.18636
- PDF: https://arxiv.org/pdf/2612.18636
- El Khadir 2019: https://arxiv.org/abs/1909.07546
- Blekherman, convex forms not SOS: https://arxiv.org/abs/0910.0656
- Saunderson 2023, DOI: https://doi.org/10.1287/moor.2022.1273
