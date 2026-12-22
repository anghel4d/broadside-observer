---
title: "The Exponential Time Hypothesis is False"
authors:
  - "OpenAI"
year: 2026
venue: "openai/math preprint, 17 Oct 2026, revised 25 Oct 2026"
arxiv: null
doi: null
source: "https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf"
version_reviewed: "25 Oct revision: abstract and opening of the introduction; algorithm and proofs not checked; Quanta coverage of 21 Dec 2026 read in part"
topics:
  - "complexity"
  - "sat"
  - "exponential-time-hypothesis"
  - "counting-algorithms"
  - "ai-mathematics"
seed_rank: 2943
seed_batch: "curiosity-2026-12-23"
reviewed: "2026-12-23"
pool: "maths-foundations"
relevance_score: 9
cites: []
see: []
---

# The Exponential Time Hypothesis is False

## One-sentence takeaway

A deterministic algorithm counts the satisfying assignments of any k-CNF formula in 2^{o(n)} time and polynomial space, refuting ETH, SETH, Gap-ETH and NSETH.

## Why it's lovely

A quarter-century assumption under a whole field of conditional lower bounds fell the unexpected way, and by exact counting. An earlier radar run noted it for Frontier but no card was minted, so it enters the library here.

## Key ideas

- For fixed k and at most Dn clauses the running time is 2^{O(n / sqrt(log n))} times a polynomial.
- Shared polynomial variables are made to factor after fixing a few linear measurements, using an auxiliary matrix and interpolation.
- Consequences include 2^{o(v)} counting of independent sets and q-colourings, and a circuit lower bound for E^NP.
- A later preprint (2612.27184) builds a subexponential randomized TSP algorithm on it.
- Quanta reports that Anthropic announced it had separately refuted ETH.

## Caveats

Does not put NP in subexponential time under general polynomial reductions and does not settle P vs NP. The savings are asymptotic; I saw no claim of a practical SAT speed-up. AI-produced preprint under an organisational author; peer-review status not established here.

## Links

- PDF (openai/math): https://github.com/openai/math/blob/main/preprints/The-Exponential-Time-Hypothesis-is-False-October-25-2026/paper.pdf
- Quanta: https://www.quantamagazine.org/disproof-of-a-flagship-hypothesis-leaves-computer-scientists-reeling-20261221/
- Subexponential TSP follow-up: https://arxiv.org/abs/2612.27184
