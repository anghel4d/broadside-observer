---
title: "Explicit O(1) Tree Code"
authors:
  - "Samuel Dittmer"
  - "Rafail Ostrovsky"
year: 2026
venue: "arXiv preprint (cs.IT; cross-listed cs.CC)"
arxiv: "2611.35200"
doi: null
source: "https://arxiv.org/abs/2611.35200"
version_reviewed: "v1"
topics:
  - "tree-codes"
  - "interactive-communication"
  - "coding-theory"
  - "streaming-encoders"
seed_rank: 2764
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Explicit O(1) Tree Code"
    url: "https://arxiv.org/abs/2611.35200"
    year: 2026
    arxiv: "2611.35200"
    doi: null
see: []
---

# Explicit O(1) Tree Code

## One-sentence takeaway

The paper claims the first efficiently computable infinite binary tree code with constant rate, constant relative distance and constant alphabet, the object Schulman proved exists more than thirty years ago for noisy interactive communication. The online encoder emits one symbol per input bit using O(t) total word operations and O(log²(t+2)) worst case per bit.

## Why it's lovely

A tree code is an error-correcting code for conversations rather than messages. Every time two input streams diverge, their encodings must from then on differ in a constant fraction of every window. That holds even if the inputs agree again forever after, so neither party ever needs to know how long the talk will last. Schulman's existence proof (1992–96) was random. Thirty years of explicit attempts kept either the alphabet constant or the distance constant, never both, and two polynomial-time candidates (Moore–Schulman; Ben Yaacov–Cohen–Narayanan) still rest on open conjectures. The trick here is almost arithmetic folklore: a check symbol built from reciprocal sums Σ w_j/(t−j) over F_p, which has fewer zeros than nonzero coefficients. Shifting those terms inside a vector space F_p^{8d} upgrades the sparsity bound to constant distance. For Broadside the bridge is lockstep networking and agent protocols: a tree code is exactly what you'd want under an interactive protocol that must survive bit errors without ever resynchronising from scratch. That bridge is my reading, not the paper's.

## Key ideas

- **Theorem 1.** There is a uniform tree code with an O(1) alphabet and constant relative distance. A label at depth t costs O(t) word operations or O(t²) bit operations, and labels are computed online.
- **Two layers.** A local encoder (a length-r convolution in the Rabani/Peczarski line, applied twice, the second time on residue classes mod r, as in Lodge–Young's interleaving) protects short runs, so at least ℓ/4 of ℓ local symbols differ. A packet layer runs a large-alphabet tree code over F_p^d, with depth 2^{Θ(√λ)} in the input-symbol bit length λ.
- **Reciprocal-sum check symbols.** Lemma 4: Σ_{j<t} w_j/(t−j) over F_p has fewer zeros (as t varies) than nonzero w_j. On its own that only gives Θ(1/√n) distance. A shift into F_p^{8d} restores a constant.
- **Infinite from finite.** Smearing (Evans–Klugerman–Schulman) stitches finite codes into an infinite one with distance at least δ/2 (Theorem 12).
- **Prior table.** EKS94 (rate Ω(1/log n)), Cohen–Haeupler–Schulman 2018 (Ω(1/log log n) rate), Gelles et al. and Ben Yaacov–Cohen–Yankovitz (sub-constant distance), Yankovitz 2026 (Ω(1/log log n) distance), and Braverman 2012 (both constant, but subexponential time).

## Caveats

This is a v1 preprint, unrefereed, and the claim is strong enough that a community check matters. The constants are deliberately unoptimised (likely very large), and word size grows like ⌈C log₂(N+2)⌉ bits for inputs of length N. The guarantee covers windows from the first point of divergence. Later-divergence windows may be poor, which the authors note is consistent with Cohen–Schulman–Srivastava's rate–immediacy barrier. The acknowledgments say AI was used to search the literature and check for errors. I read the introduction, the technique overview, Theorem 1 and Theorem 12, not every lemma.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.35200
- PDF: https://arxiv.org/pdf/2611.35200
