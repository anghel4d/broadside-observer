---
title: "The Post Correspondence Problem with Four Pairs"
authors:
  - "Vesa Halava"
  - "Ville Salo"
year: 2026
venue: "arXiv preprint (cs.FL)"
arxiv: "2612.09469"
doi: null
source: "https://arxiv.org/abs/2612.09469"
version_reviewed: "v1, 6 Dec 2026 (abstract, introduction, running example, start of §2 on restricted binary tag systems, references)"
topics:
  - "post-correspondence-problem"
  - "undecidability"
  - "tag-systems"
  - "string-rewriting"
  - "lean-formalization"
  - "computability"
seed_rank: 2838
seed_batch: "curiosity-2026-12-09"
reviewed: "2026-12-09"
pool: "languages"
relevance_score: 8
lineage: foundations-of-computing
cites:
  - title: "The Post Correspondence Problem with Four Pairs"
    url: "https://arxiv.org/abs/2612.09469"
    year: 2026
    arxiv: "2612.09469"
    doi: null
  - title: "A variant of a recursively unsolvable problem"
    url: "https://doi.org/10.1090/S0002-9904-1946-08555-9"
    year: 1946
    arxiv: null
    doi: "10.1090/S0002-9904-1946-08555-9"
  - title: "Undecidability in binary tag systems and the Post correspondence problem for five pairs of words"
    url: "https://doi.org/10.4230/LIPIcs.STACS.2015.649"
    year: 2015
    arxiv: null
    doi: "10.4230/LIPIcs.STACS.2015.649"
  - title: "Undecidability in binary tag systems and the Post correspondence problem for four pairs of words (preprint)"
    url: "https://arxiv.org/abs/1312.6700"
    year: 2013
    arxiv: "1312.6700"
    doi: null
  - title: "A detailed verification of Neary's PCP(5) construction"
    url: "https://arxiv.org/abs/2611.29559"
    year: 2026
    arxiv: "2611.29559"
    doi: null
  - title: "P-completeness of cellular automaton rule 110"
    url: "https://doi.org/10.1007/11786986_13"
    year: 2006
    arxiv: null
    doi: "10.1007/11786986_13"
  - title: "The (generalized) Post correspondence problem with lists consisting of two words is decidable"
    url: "https://doi.org/10.1016/0304-3975(89)90080-7"
    year: 1982
    arxiv: null
    doi: "10.1016/0304-3975(89)90080-7"
see: []
---

# The Post Correspondence Problem with Four Pairs

## One-sentence takeaway

Post's domino puzzle (find a sequence of word-pair tiles whose top and bottom concatenations agree) is undecidable with exactly four pairs of binary words, which narrows the open gap to three pairs, since two pairs are decidable; the reduction comes with a Lean 4 formalization.

## Why it's lovely

PCP is the friendliest undecidable problem there is. You can explain it with two tiles on a napkin: X = (10 over 0) and Y = (0 over 01) give the solution XY, because 0·10 = 01·0. Asking how few tiles still let you encode a Turing machine has been a long, slightly messy chase. Two pairs were proved decidable by Ehrenfeucht–Karhumäki–Rozenberg in 1982. Neary claimed four pairs in a 2013 preprint, but his published construction uses five. Halava just published a detailed verification of the five-pair case. This paper gets to four with a new trick. Each block of the tag word gets two equal-length encodings, and the freedom to choose between them controls where certain symbols sit in one appendant, which forces every match to start in the intended configuration. The chain goes Turing machine → cyclic tag system (Neary–Woods, the Rule 110 lineage) → restricted binary tag system → four dominoes. For ano and its standing rules, this is a vivid warning, and a fun one: a rewriting system with a binary alphabet and two rules (b ↦ b, c ↦ P), deleting a fixed prefix each step, is already enough to make "does any match exist?" unanswerable.

## Key ideas

- **Theorem 1.** PCP(4) is undecidable for lists of four distinct pairs of nonempty binary words. Status: PCP(2) is decidable, PCP(3) remains open.
- **Binary tag systems.** Alphabet {b, c}, deletion number d ≥ 2, step W ↦ W[d:] R(W[0]), with R(b) = b and R(c) = P = Ub under length and position constraints (|P| = 1 + qk, k = d − 1). The initial word is P[2k:].
- **New simulation.** Cyclic tag systems are simulated by these binary tag systems using two equal-length encodings per block, which lets the construction place selected symbols of one appendant at controlled positions.
- **Four-pair encoding.** Groups of tiles encode successive tag steps, and the unmatched suffix records the current tag word. The converse direction shows every PCP solution splits into groups of the required form starting from the intended word.
- **Formalization.** A companion Lean 4.35.0 development reduces Turing-machine halting to PCP(4), building on Halava's Lean PCP(5) formalization (Zenodo).

## Caveats

This is a v1 preprint. The PCP(4) Lean development is cited as "to appear", so it was not public when I reviewed this, and I could not check it. Only the PCP(5) Lean artifact is on Zenodo. The worked-example appendants are hundreds of symbols long: the result is about the threshold, not small instances. I read the abstract, introduction, running example and the start of §2, not the full correctness proofs in §§3–4. The ano bridge is my framing.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.09469
- PDF: https://arxiv.org/pdf/2612.09469
- Lean PCP(5) formalization (Halava, Zenodo): https://doi.org/10.5281/zenodo.24778217
