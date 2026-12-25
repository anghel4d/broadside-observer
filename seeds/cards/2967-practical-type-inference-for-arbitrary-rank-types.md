---
title: "Practical Type Inference for Arbitrary-Rank Types"
authors:
  - "Simon Peyton Jones"
  - "Dimitrios Vytiniotis"
  - "Stephanie Weirich"
  - "Mark Shields"
year: 2007
venue: "Journal of Functional Programming 17(1), pp. 1–82"
arxiv: null
doi: "10.1017/S0956796806006034"
source: "https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/putting.pdf"
version_reviewed: "Author online post-print (31 July 2007 revision, 88 pages, with minor post-publication clarifications noted on p. 2), read: abstract, introduction, bidirectional type-checking/inference architecture, subsumption and deep skolemization, monadic implementation structure, and Section 9 related work"
topics:
  - "type-inference"
  - "higher-rank-polymorphism"
  - "bidirectional-typing"
  - "local-type-inference"
  - "subsumption"
  - "compilers"
seed_rank: 2967
seed_batch: "archive-2026-12-26"
reviewed: "2026-12-26"
pool: "languages"
relevance_score: 9
lineage: type-inference
cites:
  - title: "Local Type Inference"
    url: "https://doi.org/10.1145/345099.345100"
    year: 2000
    arxiv: null
    doi: "10.1145/345099.345100"
  - title: "Putting Type Annotations to Work"
    url: "https://doi.org/10.1145/237721.237729"
    year: 1996
    arxiv: null
    doi: "10.1145/237721.237729"
see:
  - "1664-local-type-inference"
  - "2950-monadic-regions"
---

# Practical Type Inference for Arbitrary-Rank Types

## One-sentence takeaway

Combining Odersky–Läufer arbitrary-rank type annotations with Pierce–Turner bidirectional propagation yields a concise, predicative, monadically structured type inference engine that handles arbitrary-rank polymorphism with minimal programmer annotations.

## Why it matters here

`ano` needs expressive polymorphism—including rank-2 idioms such as monadic regions (2950) and `runST`-style encapsulation—without forcing programmers to annotate every lambda or losing Damas–Milner ergonomics. This paper is the canonical implementor's blueprint: it shows how a standard Hindley–Milner type checker extends cleanly to arbitrary-rank types simply by threading an `Expected Rho` direction (checking vs. inference) through a monadic type checker. The `ano` bridge is mine.

## Key ideas

- **Odersky–Läufer + bidirectional propagation.** Starting from Odersky and Läufer's arbitrary-rank annotation system (which requires annotations on every higher-rank lambda binder), the authors apply Pierce and Turner's local type inference (1664) so that known outer type signatures push polymorphic types inward into lambda arguments and sub-expressions, eliminating redundant annotations.
- **Checking vs. inference via `Expected Rho`.** Every expression type-checker takes an `Expected Rho` parameter—either `Infer ref` (synthesize a type and write it to a mutable reference) or `Check rho` (verify against a known expected type)—unifying synthesis and checking in one compact monadic implementation.
- **Deep skolemization and subsumption.** Checking whether a polymorphic type `sigma1` is at least as polymorphic as `sigma2` (`subsCheck`) skolemizes quantified variables deeply on the right and instantiates on the left, ensuring rigid type variables cannot escape their scope.
- **Predicative sweet spot.** Type variables are only ever instantiated with monotypes (`tau`), never polytypes; this keeps unification first-order and the inference engine simple while still supporting arbitrary-rank function arguments (including rank-2 encapsulation like `runST`).
- **Executable tutorial architecture.** The paper presents a complete Haskell implementation of both a baseline Damas–Milner checker and its arbitrary-rank extension, structured with a type-checking monad carrying mutable meta-type-variable references.

## Caveats

- **No impredicativity.** Polymorphic types cannot instantiate type variables (e.g., lists of polymorphic functions such as `[forall a. a -> a]` are outside the system); supporting impredicativity requires substantially heavier machinery (as in MLF or later GHC extensions).
- **Order- and annotation-sensitive.** Because checking flows from known signatures downward, certain idioms (such as unannotated higher-rank lambdas in inference position) still require an explicit annotation.
- **Reviewed copy note.** The reviewed PDF is the authors' 31 July 2007 online revision incorporating minor errata fixes to Sections 7.1, 7.2, and 8.1 relative to the January 2007 JFP print issue.

## Links

- Author post-print PDF (Microsoft Research, as read): https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/putting.pdf
- DOI (Journal of Functional Programming): https://doi.org/10.1017/S0956796806006034
