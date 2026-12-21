---
title: "Tacit Definition"
authors:
  - "Roger K. W. Hui"
  - "Kenneth E. Iverson"
  - "Eugene E. McDonnell"
year: 1991
venue: "Proceedings of the International Conference on APL (APL '91), ACM SIGAPL APL Quote Quad 21(4), pp. 202–211"
arxiv: null
doi: "10.1145/114055.114077"
source: "https://www.jsoftware.com/papers/TacitDefn.htm"
version_reviewed: "jsoftware.com archival HTML (TacitDefn1.htm, full paper): Introduction, Section A (Tacit Programming: cells/rank, forks, composition), Section B (inductive translation from explicit to tacit form and J 3.1 parallel-stack parser : 11), Section C (FinnAPL Idiom Library translations), Section D (generalized inner product and orthogonal systems), Appendices A–B"
topics:
  - "array-languages"
  - "tacit-programming"
  - "combinators"
  - "j-language"
  - "apl"
  - "rank-polymorphism"
seed_rank: 2926
seed_batch: "archive-2026-12-20"
reviewed: "2026-12-20"
pool: "languages"
relevance_score: 9
lineage: array-languages
cites:
  - title: "A Dictionary of APL"
    url: "https://doi.org/10.1145/36983.36984"
    year: 1987
    arxiv: null
    doi: "10.1145/36983.36984"
  - title: "Phalanx and Fork"
    url: "https://www.jsoftware.com/papers/fork.htm"
    year: 1988
    arxiv: null
    doi: null
  - title: "Operators"
    url: "https://doi.org/10.1145/357073.357074"
    year: 1978
    arxiv: null
    doi: "10.1145/357073.357074"
see:
  - "091-apl-since-1978"
  - "156-operators"
  - "1046-apl-question-hui-iverson-mcdonnell-whitney"
  - "2301-expressing-numpy-broadcasting-via-verb-rank-in-j"
---

## One-sentence takeaway

Hui, Iverson, and McDonnell formalize point-free ("tacit") function definition in J via forks (`f g h`), composition (`@`), and rank (`"`), proving inductively that any explicit sentence over `x.` and `y.` (outside modifier arguments) translates mechanically into a tacit verb via a parallel-stack parser.

## Why it matters here

`ano` inherits directly from the J → BQN tacit lineage: forks/trains, rank polymorphism, and point-free array pipelines are central to how `ano` expresses columnar ECS transforms without explicit loop binders. Seeing the original inductive completeness proof and the parallel-stack explicit-to-tacit compiler (`: 11`) gives a clean blueprint for desugaring explicit blocks into fused point-free IR or offering automated tacit refactoring in `ano`'s toolchain.

## Key ideas

- **Three pillars of tacit J.** Expressive point-free programming rests on (1) *cells and rank* (every verb carries intrinsic rank and `"` re-ranks it over k-cells without explicit loops), (2) *forks* (`(f g h) y = (f y) g (h y)` and `x (f g h) y = (x f y) g (x h y)`, generalizing hooks and longer trains), and (3) *composition* (`@`, `&:`, `&`) plus identity verbs `[` and `]`.
- **Inductive completeness proof.** For any noun-producing sentence `s` on `x.` and `y.` that does not pass `x.` or `y.` as an argument to an adverb or conjunction (after substituting local assignments `d=.rhs`), base cases map `x. -> [`, `y. -> ]`, and constant noun `a -> a"_`; inductively, monadic `f q` maps to `f@(q T)` and dyadic `p f q` maps to `(p T) f (q T)`.
- **Parallel-stack translator (`T =. : 11`).** Rather than building a separate AST compiler, J 3.1 piggybacks on its 4-token right-to-left shift-reduce parser: a parallel stack mirrors every reduction, emitting verb compositions and forks whenever the primary stack applies a verb to nouns.
- **Idiomatic expressiveness.** Annotated translations of the first ten FinnAPL idioms (e.g., nub, matrix norms) and McConnell's generalized inner product / orthogonal systems show that tacit forms remain compact and algebraically manipulable once rank and forks replace ad-hoc axis brackets.

## Caveats

The translation theorem explicitly excludes sentences where `x.` or `y.` are passed as arguments to adverbs or conjunctions, and excludes control-flow constructs (added later in J). Mechanical translation via `f@(q T)` and `(p T) f (q T)` can produce verbose, deeply nested trains compared to hand-crafted tacit idioms (for instance, failing to spot hook simplifications or algebraic rewrites), and the 1991 J 3.1 syntax (`x.`, `y.`, `: 11`) predates later J revisions (`13 :` and `x`/`y`).

## Links

- Archival HTML (jsoftware.com): https://www.jsoftware.com/papers/TacitDefn.htm
- Main text HTML: https://www.jsoftware.com/papers/TacitDefn1.htm
- DOI (APL '91): https://doi.org/10.1145/114055.114077
