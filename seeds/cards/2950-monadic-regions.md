---
title: "Monadic Regions"
authors:
  - "Matthew Fluet"
  - "Greg Morrisett"
year: 2004
venue: "Proceedings of the Ninth ACM SIGPLAN International Conference on Functional Programming (ICFP '04); revised and extended in Journal of Functional Programming 16(4–5): 485–545, 2006"
arxiv: null
doi: "10.1145/1016850.1016867"
source: "https://www.cambridge.org/core/services/aop-cambridge-core/content/view/DD56B542BFFEB2F3F8206EBB95FE777B/S095679680600596Xa.pdf/div-class-title-monadic-regions-div.pdf"
version_reviewed: "Journal of Functional Programming 2006 extended version (61 pages, open access at Cambridge Core), read: abstract, capsule review, background, Section 2 (From ST to RGN), target language FRGN overview, conclusions and future work"
topics:
  - "region-memory"
  - "monads"
  - "parametric-polymorphism"
  - "st-monad"
  - "type-systems"
  - "system-f"
  - "memory-management"
seed_rank: 2950
seed_batch: "archive-2026-12-24"
reviewed: "2026-12-24"
pool: "languages"
relevance_score: 8
lineage: region-memory
cites:
  - title: "Region-Based Memory Management"
    url: "https://doi.org/10.1006/inco.1996.2613"
    year: 1997
    arxiv: null
    doi: "10.1006/inco.1996.2613"
  - title: "Lazy Functional State Threads"
    url: "https://doi.org/10.1145/178243.178246"
    year: 1994
    arxiv: null
    doi: "10.1145/178243.178246"
see:
  - "2280-lightweight-monadic-regions"
  - "030-region-based-memory-management"
  - "133-region-based-memory-management-in-cyclone"
  - "1008-linear-regions-are-all-you-need"
---

# Monadic Regions

## One-sentence takeaway

Region-based memory management does not need a special type-and-effects system: a family of monads generalizing Haskell's ST monad, plus ordinary parametric polymorphism and explicit witness functions for the "outlives" relation between regions, can encode the Tofte–Talpin region calculus through a type- and meaning-preserving translation.

## Why it matters here

Regions and arenas are central to Anoptic's allocators and to ano's memory story, and the library already holds Tofte–Talpin (030), Cyclone regions (133) and the follow-up Lightweight Monadic Regions (2280), which cites this paper. This is the missing source of that thread: it explains why nested region lifetimes can be policed by the same parametricity trick that makes `runST` safe, which is directly relevant when designing typed arena or region handles. The ano bridge is mine.

## Key ideas

- **ST as a one-region `letregion`.** `runST :: (∀s. ST s a) → a` creates a store, allows allocation, and discards it, with parametricity guaranteeing no dangling references escape. But a nested `runST` cannot touch an outer store, so plain ST cannot express nested regions.
- **The RGN monad family.** Indexed by a state and a region, RGN allows computations in one region to be shifted into another when the first outlives the second.
- **Witnesses of outlives.** Explicit functions witnessing region subtyping (`r1 ≽ r2`) are the key device; they cannot be forged and are introduced only by entering a new region via `letRGN`. If region lifetimes are properly nested, any set of coexisting regions has one that outlives the others, which lets a single region bound a set of effects.
- **FRGN.** The target language is System F extended with region primitives; no new type-system machinery beyond parametric polymorphism is required. The paper gives its dynamic and static semantics and type soundness.
- **Translation.** A type- and meaning-preserving translation from the Single Effect Calculus (derived from the Tofte–Talpin calculus) into FRGN, with discussion of region-polymorphic recursion and effect polymorphism.

## Caveats

- A theoretical encoding: no implementation or performance evaluation, and the formal translation is technically involved.
- Passing witnesses and handles explicitly adds notational overhead; the authors leave implicit passing via type classes as future work.
- Original Tofte–Talpin regions can waste memory; whether Cyclone's fixes (unique pointers, dynamic regions) can be encoded similarly is left open.
- Reviewed from the 2006 JFP extended version, not the 8-page ICFP 2004 paper.

## Links

- JFP 2006 extended version PDF (Cambridge Core, open access, as read): https://www.cambridge.org/core/services/aop-cambridge-core/content/view/DD56B542BFFEB2F3F8206EBB95FE777B/S095679680600596Xa.pdf/div-class-title-monadic-regions-div.pdf
- DOI (JFP 2006): https://doi.org/10.1017/S095679680600596X
- DOI (ICFP 2004 proceedings): https://doi.org/10.1145/1016850.1016867
