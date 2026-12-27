---
title: "Combinators for Bidirectional Tree Transformations: A Linguistic Approach to the View-Update Problem"
authors:
  - "J. Nathan Foster"
  - "Michael B. Greenwald"
  - "Jonathan T. Moore"
  - "Benjamin C. Pierce"
  - "Alan Schmitt"
year: 2007
venue: "ACM Transactions on Programming Languages and Systems 29(3), Article 17"
arxiv: null
doi: "10.1145/1232420.1232424"
source: "https://www.cis.upenn.edu/~bcpierce/papers/lenses-toplas-final.pdf"
version_reviewed: "Authors' final TOPLAS manuscript (64 pages, UPenn), read: abstract, introduction, address-book example, semantic foundations and lens laws, generic and tree combinators, conditionals, list lenses, relational lenses, related work, and conclusions"
topics:
  - "lenses"
  - "bidirectional-transformations"
  - "view-update"
  - "combinators"
  - "optics"
  - "data-synchronization"
seed_rank: 2979
seed_batch: "archive-2026-12-28"
reviewed: "2026-12-28"
pool: "languages"
relevance_score: 9
lineage: optics
cites:
  - title: "Update Semantics of Relational Views"
    url: "https://doi.org/10.1145/319628.319634"
    year: 1981
    arxiv: null
    doi: "10.1145/319628.319634"
  - title: "Relational Lenses: A Language for Updatable Views"
    url: "https://doi.org/10.1145/1142351.1142399"
    year: 2006
    arxiv: null
    doi: "10.1145/1142351.1142399"
  - title: "The Formal Semantics of Programming Languages: An Introduction"
    url: "https://mitpress.mit.edu/9780262731034/the-formal-semantics-of-programming-languages/"
    year: 1993
    arxiv: null
    doi: null
see:
  - "713-the-formal-semantics-of-programming-languages-an-introductio"
---

# Combinators for Bidirectional Tree Transformations: A Linguistic Approach to the View-Update Problem

## One-sentence takeaway

A lens pairs a `get` that extracts an abstract view from concrete data with a `putback` that writes an edited view back, and a small typed combinator language builds composite bidirectional transformations whose round-trip laws and (absent recursion) totality follow compositionally.

## Why it matters here

`ano` and Anoptic both juggle derived views of authoritative state: projections of ECS components, editor-facing views of world data, and synchronized replicas. This is the foundational lenses paper, and it shows how to make the forward and backward directions one program with explicit laws rather than two hand-written converters that drift apart. It is also the concrete getter/setter substrate that profunctor optics (1057) later generalize. The `ano` bridge is mine.

## Key ideas

- **Lens laws.** A lens `l` from concrete set `C` to abstract set `A` has a partial get and a partial putback. Well-behavedness requires GetPut (putting back the unchanged view yields the original) and PutGet (getting after a putback returns exactly what was put). The optional PutPut law, under which the last putback wins, defines *very* well-behaved lenses.
- **Totality as a type.** A total lens is defined on all of `C` and all of `A × C`. Each combinator carries a type declaration, so well-typed composite lenses are well-behaved and recursion-free ones are total by construction. A distinguished missing value `Ω` lets putback create new concrete structures.
- **Generic and tree combinators.** Identity, sequential composition `l; k`, and constants work over any data. Trees are finite, unordered, edge-labeled maps, manipulated by `hoist`/`plunge`, `xfork` (split children by name, route each part through its own lens, recombine), `map`, copy/merge, and conditionals.
- **Recursion via domain theory.** Lenses are ordered by definedness and form a cpo, so continuous combinators support recursive lenses such as bidirectional list mapping, reversal, and a filter whose putback weaves the updated list back together with the elements that were filtered out.
- **Relational and real-world use.** Flattening, pivoting, and transposing combinators prepare lists of records for synchronization, and an extended example maps HTML browser bookmarks to an abstract bookmark format for the Harmony synchronizer.

## Caveats

- **PutPut is not enforced.** `map`, `flatten`, `merge`, and conditionals violate PutPut, so applying edits incrementally can differ from applying them all at once.
- **State-based and projection-oriented.** Lenses see only the final edited state, not an edit trace, and the design targets projection and rearrangement of trees; classical relational view-update problems such as inverting joins are left to later work.
- **Types were checked by hand.** At publication the compiler offered only runtime checks; mechanized static typechecking and an algebraic theory for optimizing lens expressions are listed as future work. Totality of recursive lenses needs global reasoning.
- **Reviewed copy.** The UPenn PDF is the authors' final manuscript with placeholder volume and page numbers; proofs live in a separate electronic appendix.

## Links

- Authors' final manuscript PDF (UPenn, as read): https://www.cis.upenn.edu/~bcpierce/papers/lenses-toplas-final.pdf
- DOI (ACM Transactions on Programming Languages and Systems): https://doi.org/10.1145/1232420.1232424
