---
title: "The word problem for the S combinator is decidable"
authors:
  - "Yixuan Sun"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.37850"
doi: null
source: "https://arxiv.org/abs/2612.37850"
version_reviewed: "arXiv v1 PDF. Abstract, algorithm statement and proof strategy (sections 1-2)"
topics:
  - "combinatory-logic"
  - "term-rewriting"
  - "decidability"
  - "lean-formalization"
seed_rank: 2959
seed_batch: "curiosity-2026-12-25"
reviewed: "2026-12-24"
pool: "languages"
relevance_score: 8
---

# The word problem for the S combinator is decidable

## One-sentence takeaway

Whether two terms built only from the combinator S are convertible is decidable, answering a question Barendregt asked in 1975 (RTA Problem 97).

## Why it matters here

One rewrite rule, S x y z = (x z)(y z), generates terms that grow without ending, yet equality under it can still be decided. It is a clean case of getting a terminating equality check for a system whose evaluation does not terminate, which is the kind of question a rule language such as ano meets; that bridge is mine, not the paper's.

## Key ideas

- The algorithm aligns whole right spines by subdividing spine edges, then recurses on the pairs of left operands.
- On convertible inputs it builds the unique least common reduct; otherwise it finds a disagreement at a finite depth, even when neither term has a head normal form.
- Term size does not decrease across recursive calls, so termination is argued in the conversion quotient with stages indexed up to ω + ω.
- The algorithm and its correctness proof are formalized in Lean 4 in a public repository.

## Caveats

- arXiv v1, a single author, not peer reviewed.
- I did not build or audit the Lean development.
- This is about S alone; conversion for combinatory logic with S and K is undecidable (general background, not from this paper).

## Links

- Abstract: https://arxiv.org/abs/2612.37850
- PDF: https://arxiv.org/pdf/2612.37850
- Lean: https://github.com/Lampese/s-word-problem
