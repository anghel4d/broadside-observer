---
title: "The random k-SAT threshold is at most the survey propagation prediction"
authors:
  - "Dimitris Achlioptas"
  - "Fedor Vorobyev"
year: 2026
venue: "arXiv preprint (math.PR, cs.DM, math-ph)"
arxiv: "2611.40512"
doi: null
source: "https://arxiv.org/abs/2611.40512"
version_reviewed: "v1"
topics:
  - "random-k-sat"
  - "satisfiability-threshold"
  - "survey-propagation"
  - "cavity-method"
  - "interpolation-method"
  - "statistical-physics-of-computation"
seed_rank: 2785
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "The random k-SAT threshold is at most the survey propagation prediction"
    url: "https://arxiv.org/abs/2611.40512"
    year: 2026
    arxiv: "2611.40512"
    doi: null
  - title: "Proof of the satisfiability conjecture for large k (Ding, Sly, Sun; Ann. of Math. 196, 2022)"
    url: "https://arxiv.org/abs/1411.0650"
    year: 2022
    arxiv: "1411.0650"
    doi: null
  - title: "An upper bound of 4.268 for the random 3-SAT satisfiability threshold (Vorobyev)"
    url: "https://arxiv.org/abs/2610.10599"
    year: 2026
    arxiv: "2610.10599"
    doi: null
see:
  - "2090-limiting-random-sat-thresholds-sharp-variance-and-computability"
  - "2076-the-mezardparisi-formula-for-diluted-spin-glasses"
---

# The random k-SAT threshold is at most the survey propagation prediction

## One-sentence takeaway

For every k ≥ 3, the satisfiability threshold of random k-SAT is at most the one-step replica-symmetry-breaking value predicted by Survey Propagation. So random 3-SAT formulas with clause density above **4.26678429403** are unsatisfiable w.h.p., and the SP value can be certified to any precision in O(k² b¹⁰) bit operations.

## Why it's lovely

The number 4.267 has been folklore since the early 2000s. Physicists (Mézard, Parisi, Zecchina, Mertens) got it from the cavity method, a non-rigorous calculation about clustered solution spaces on random trees, and it also powered Survey Propagation, a message-passing solver that crushed hard random instances. Ding, Sly and Sun proved the prediction exact for "sufficiently large k" (an upper-bound analysis needing k ≥ 3269 as written). The case everyone actually cares about, k = 3, stayed open. This paper closes the upper half for all k ≥ 3. It runs SP from the point mass δ_{1/2} as an iteration on probability laws on the limiting random factor tree, proves that it converges with the integrability interpolation needs, and shows the "complexity" has a unique zero. Combined with the recent proof of the threshold's existence (Carenini) that the paper cites, the physicists' upper bound is now a theorem at k = 3. For Broadside this is a satisfying example of a heuristic algorithm (belief and survey propagation) whose fixed point turns out to be the exact phase boundary. The bridge is mine.

## Key ideas

- **Theorem 1 (reduction).** If SP started from any law on [0,1) converges at density r to a nontrivial limit with finite expected log-cost and nonpositive complexity, then r_k ≤ r. At every density above r, every assignment violates a linear number of clauses with exponentially high probability.
- **Theorem 2.** For every k ≥ 3, SP from δ_{1/2} satisfies those hypotheses on an explicit interval H_k, and its complexity has a unique zero r_1RSB(k). Hence r_k ≤ r_1RSB(k).
- **Certified table.** r_1RSB(3) ∈ [4.2667842934986, 4.2667842940288], r_1RSB(4) ∈ [9.932385170, 9.932389462], …, up to k = 10. Theorem 4 gives a fast refinement algorithm (Brent-style multiprecision).
- **Proof shape.** It uses the Franz–Leone / Panchenko–Talagrand interpolation, with SP supplying the trial input as in DSS. Abstract sufficient conditions are checked uniformly for k ≥ 10, then k = 3…9 case by case. Some ascent inequalities are proved in Lean, under a finite-inverse-moment assumption that a truncation argument removes.

## Caveats

This is a v1 preprint and an **upper bound only**: a matching lower bound for small k (DSS's harder half) is not claimed. The paper relies on Carenini's ECCC report for the threshold's existence, and I did not check that report. Its relation to OpenAI's earlier limiting-threshold claim (card 2090) is not discussed. I read the abstract, the introduction and contribution statements, Table 1 and the Lean remark, not the SP convergence proofs. No AI-use statement appears in the parts I read.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.40512
- PDF: https://arxiv.org/pdf/2611.40512
- Ding–Sly–Sun (arXiv): https://arxiv.org/abs/1411.0650
