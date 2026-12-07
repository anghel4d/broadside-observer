---
title: "Reference Counting as a Computational Interpretation of Linear Logic"
authors:
  - "Jawahar Chirimar"
  - "Carl A. Gunter"
  - "Jon G. Riecke"
year: 1996
venue: "Journal of Functional Programming 6(2), 195–244, March 1996"
arxiv: null
doi: "10.1017/S0956796800001660"
source: "https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0956796800001660"
version_reviewed: "Cambridge University Press PDF (50 pages), read for the abstract, capsule review, introduction, the reference-counting operations, the correctness and allocation-independence theorems (6, 7), Section 6 (linear logic and memory, Theorem 9) and the Section 7 discussion; most appendix proofs were skimmed"
topics:
  - "reference-counting"
  - "linear-logic"
  - "operational-semantics"
  - "in-place-update"
  - "call-by-need"
  - "memory-graph"
  - "functional-programming"
seed_rank: 2828
seed_batch: "archive-2026-12-08"
reviewed: "2026-12-08"
pool: "languages"
relevance_score: 7
lineage: memory-reclamation
cites:
  - title: "Linear Logic"
    url: "https://doi.org/10.1016/0304-3975(87)90045-4"
    year: 1987
    arxiv: null
    doi: "10.1016/0304-3975(87)90045-4"
  - title: "An Efficient, Incremental, Automatic Garbage Collector"
    url: "https://doi.org/10.1145/360336.360345"
    year: 1976
    arxiv: null
    doi: "10.1145/360336.360345"
  - title: "Computational Interpretations of Linear Logic"
    url: "https://doi.org/10.1016/0304-3975(93)90181-R"
    year: 1993
    arxiv: null
    doi: "10.1016/0304-3975(93)90181-R"
  - title: "Linear Types Can Change the World!"
    url: "https://homepages.inf.ed.ac.uk/wadler/papers/linear/linear.ps"
    year: 1990
    arxiv: null
    doi: null
  - title: "Minimizing Reference Count Updating with Deferred and Anchored Pointers for Functional Data Structures"
    url: "https://doi.org/10.1145/185009.185016"
    year: 1994
    arxiv: null
    doi: "10.1145/185009.185016"
see:
  - "2796-an-efficient-incremental-automatic-garbage-collector"
  - "143-computational-interpretations-of-linear-logic"
  - "148-linear-types-can-change-the-world"
---

# Reference Counting as a Computational Interpretation of Linear Logic

## One-sentence takeaway

The paper gives a linear-logic-typed functional language four explicit primitives: `share` (increment a count), `dispose` (decrement, freeing at zero), `store` (make a sharable, memoized suspension) and `fetch` (force it). It then proves that a reference-counting operational semantics for these primitives is correct and does not depend on the allocator. It also shows that the folklore claim "a value of linear type has exactly one pointer" is false under call-by-need. In its place, the paper proves a precise condition under which a linear value keeps a count of at most one and can be updated in place.

## Why it matters here

ano wants columnar updates to mutate in place when nothing else can observe the column, and to copy otherwise. This is the same rule Perceus (1859) applies with reuse tokens, and that Wadler's linear types (148) promised informally. This paper is the careful version of that promise, and it is careful in an awkward direction. Uniqueness is a property of the *path from the roots*, not of the type. A linear value reached through a memoized suspension (`store`/`fetch`, which is lazy evaluation) can pick up extra pointers. So a type system alone does not license in-place update once there is sharing or memoization. For ano's selections-as-references and standing rules, the takeaway is to treat "count = 1 along a linear path" as a runtime or analysis fact. Do not treat it as a typing fact, and keep memoized or lazily shared columns out of the in-place path. Alongside Deutsch–Bobrow (2796) and Baker 1994, this card opens the reference-counting thread the 12-04 and 12-06 archive runs asked for. The ano mapping is my reading.

## Key ideas

- **Language.** The paper uses the implicational fragment of intuitionistic linear logic (linear implication and `!`) with the term calculus of Benton, Bierman, de Paiva and Hyland, extended with PCF-style constants. Its example rewrites an SML `add` so that one use of x is a `share` into w and z, z is `dispose`d in the branch that does not need it, and numerals are `store`d.
- **Reference-counting semantics.** States are a memory graph plus a root set. `share` increments, `dispose` decrements and frees at zero, so it never leaves a dangling pointer, unlike C's `dispose`. `store` allocates a thunk, and `fetch` evaluates it once and memoizes the result through a `susp` cell. The authors say the counts are a tool for analysis: an implementation can use any collector.
- **Theorems.** Theorem 6 shows that results agree under any two allocation relations. Theorem 7 shows that the reference-counting interpreter agrees with the high-level natural semantics, up to an "already evaluated" ordering that is needed because the interpreter memoizes inside `store` and the natural semantics does not.
- **When linear means unique (Theorem 9).** Call a location *linear from the environment* if there is a path to it from a variable on which every cell holds a linear object with reference count 1. If such a location is never reallocated, then after evaluation it has either count 0 (used and freed) or count 1 and is still linear from the result. The counterexample before the theorem shows how a linear value reached through a `susp` gets two pointers. The authors use linear logic's proof theory, in which `A ⊸ !A` is not provable, to motivate why typable terms should not be able to set this up. Theorem 9 is the precise statement for typable terms.
- **Contrast with earlier designs.** Lafont's linear abstract machine keeps one pointer per linear value by copying. Lincoln and Mitchell split memory into a one-pointer space and a many-pointer space. This semantics never copies, so it admits sharing and proves exactly when uniqueness survives.
- **Code motion made explicit.** `if B then (dispose x before P) else (dispose x before Q)` equals `dispose x before (if B then P else Q)` in the high-level semantics, but the second form frees x sooner. The linear-logic primitives make these deallocation timing choices visible in the source, unlike a reference-counting interpretation of ordinary intuitionistic terms, which the discussion sketches.

## Caveats

This is theory. There is no implementation, benchmark or optimizer, and the in-place-update payoff is argued, not measured. The language is a small implicational fragment with explicit primitives that programmers would not write by hand. The authors note open questions about which linear-logic proof system suits a typed language, and the trade-off between substitutivity and type inference. Reference counts are used for reasoning, not proposed as the collector. Cycles are not addressed. Theorem 9 needs the assumption that the location is never reallocated. The ano and Perceus connections are my reading, not the paper's.

## Links

- DOI: https://doi.org/10.1017/S0956796800001660
- PDF (Cambridge Core, as read): https://www.cambridge.org/core/services/aop-cambridge-core/content/view/S0956796800001660
