---
title: "More than 2^d neighbourly simplices in R^d"
authors:
  - "Jarosław Grytczuk"
  - "Andrzej P. Kisielewicz"
  - "Krzysztof Przesławski"
year: 2026
venue: "arXiv preprint (math.CO; cross-listed math.MG)"
arxiv: "2611.35194"
doi: null
source: "https://arxiv.org/abs/2611.35194"
version_reviewed: "v1"
topics:
  - "discrete-geometry"
  - "neighbourly-simplices"
  - "counterexample"
  - "codes"
seed_rank: 2763
seed_batch: "curiosity-2026-12-01"
reviewed: "2026-11-30"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "More than 2^d neighbourly simplices in R^d"
    url: "https://arxiv.org/abs/2611.35194"
    year: 2026
    arxiv: "2611.35194"
    doi: null
see: []
---

# More than 2^d neighbourly simplices in R^d

## One-sentence takeaway

Eighteen 4-simplices in R⁴ can be arranged so that every pair meets in a 3-dimensional face. That beats Zaks's 2⁴ = 16 and, through Zaks's own doubling step, kills the conjecture S_d = 2^d in every dimension d ≥ 4 (S_d ≥ 9·2^{d−3}).

## Why it's lovely

The question is one you could ask a child with a box of tetrahedra: how many solid simplices can all pairwise share a facet-sized patch of boundary? Bagemihl asked it in 3D, Zaks settled S₃ = 8, and 2^d looked like the answer forever. The break comes from one surprising configuration. There are nine 4-simplices standing on a common hyperplane with a facet in it, one more than the eight tetrahedra possible in a hyperplane. So they can't all be pyramids over a 3D neighbourly family, and indeed 11 of the 36 pairs touch only strictly above the hyperplane. The upper-bound side turns the geometry into strings over {0, 1, ∗} ("neighbourly codes", where every two words conflict in exactly one position), which is the same move as encoding adjacency into bit patterns. Anoptic meshes are simplicial complexes, and it's fun to know that "how many simplices can all touch" is still open in 4D (18 ≤ S₄ ≤ 24). That bridge is my own, not the paper's.

## Key ideas

- **Theorem A.** There exist 18 pairwise neighbourly 4-simplices in R⁴, so S_d ≥ 18·2^{d−4} for d ≥ 4. All numerical claims can be checked by hand from the certificates in Section 3, and two independent programs verified them in exact rational arithmetic.
- **Zaks doubling.** Erect pyramids over a neighbourly family in a hyperplane H, then place a transformed copy on the other side so that every base overlaps every opposite base. The new ingredient is a "based" family of nine that is not made of pyramids.
- **Neighbourly codes.** S_d ≤ M_{d+1}, where M_k is the largest set of weight-k words over {0, 1, ∗} with distinct supports and exactly one conflict per pair. Theorem B gives M_k < (35/46)·2^k, and M_k = 3·2^{k−2} for k ≤ 8.
- **Theorem C.** S_d < (35/23)·2^d, with 18 ≤ S₄ ≤ 24, 36 ≤ S₅ ≤ 48, 72 ≤ S₆ ≤ 96, 144 ≤ S₇ ≤ 192. If the extremal 5-code is unique, then S₄ ≤ 23.
- **Theorem D (rainbow triples).** Families larger than 2^d must contain two rainbow triples (three pairwise distinct contact hyperplanes) that share two members.

## Caveats

This is a v1 preprint, unrefereed. The lower bound rests on explicit vertex coordinates (Appendix A) and is checkable. The upper bounds are combinatorial and leave a wide gap in d = 4. I read the abstract, introduction and theorem statements, not the code-counting proofs in Section 6. I found no AI-use statement in the text.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.35194
- PDF: https://arxiv.org/pdf/2611.35194
