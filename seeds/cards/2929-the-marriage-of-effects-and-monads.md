---
title: "The Marriage of Effects and Monads"
authors:
  - "Philip Wadler"
  - "Peter Thiemann"
year: 2003
venue: "ACM Transactions on Computational Logic 4(1), pp. 1–32 (journal version of Wadler, ICFP '98)"
arxiv: null
doi: "10.1145/601775.601776"
source: "https://homepages.inf.ed.ac.uk/wadler/papers/effectstocl/effectstocl.pdf"
version_reviewed: "Author preprint PDF of the TOCL version (31 pages including Appendix A proofs), read in full: introduction (the marriage, transposing effects to monads, applications, summary of results), types (Types for Effect, Types for Monad, the translation), semantics (Semantics for Effect, Semantics for Monad, translation), type reconstruction (unification, constraints, reconstruction for Effect and for Monad, translation), conclusions, references and proofs"
topics:
  - "monads"
  - "effect-systems"
  - "regions"
  - "type-inference"
  - "category-theory"
  - "programming-language-foundations"
seed_rank: 2929
seed_batch: "archive-2026-12-22"
reviewed: "2026-12-22"
pool: "languages"
relevance_score: 9
lineage: programming-language-foundations
cites:
  - title: "The Marriage of Effects and Monads (ICFP '98)"
    url: "https://doi.org/10.1145/289423.289429"
    year: 1998
    arxiv: null
    doi: "10.1145/289423.289429"
see:
  - "142-the-type-and-effect-discipline"
  - "035-notions-of-computation-and-monads"
  - "030-region-based-memory-management"
  - "2280-lightweight-monadic-regions"
---

# The Marriage of Effects and Monads

## One-sentence takeaway

Indexing the monad type with an effect, written `Tσ τ` for a computation that yields a `τ` and has effects bounded by `σ`, carries the Talpin–Jouvelot type, region and effect system over to a monadic language (types, a sound operational semantics, and a sound and complete type-and-effect reconstruction algorithm), and the typed call-by-value monad translation preserves all three.

## Why it matters here

ano needs a story for effects and regions that is principled and still inferable. The library already holds the two lineages this paper joins, effect systems (142 Talpin & Jouvelot, 030 Tofte–Talpin regions) and monads (035 Moggi), plus their later practical descendant (2280 lightweight monadic regions). This is the bridge paper, and its practical point lines up with ano's design: once a computation is labeled with the empty effect it is pure and can be optimized freely, and one that reads but does not write a region can be reordered. These ano bridges are mine, not the paper's.

## Key ideas

- **Where effects live.** In the effect system, variables and lambdas carry the empty effect and application carries a union of three effects. In the monad system, effects appear in only two places: `unit` (empty effect) and `bind` (union of two). The translation explains the effect system: application becomes two `bind`s, each `∪` in `σ ∪ σ' ∪ σ''` coming from one `bind`.
- **Regions of store.** Effects record which regions are initialised, read or written (`init(ρ)`, `read(ρ)`, `write(ρ)`), and a subeffecting rule treats effects as upper bounds. The authors note that `letregion` corresponds closely to Haskell's `runST`, with the index type standing in for a region, and that ST and IO lump all effects into one monad, which this system could refine.
- **Value polymorphism in the monad translation.** Moggi's translation was monomorphic. The paper extends it with value polymorphism (as Talpin and Jouvelot did), using an optimized translation that simplifies the semantic-preservation proof.
- **Three results transposed.** For both Effect and Monad: a type system, a semantics with a proof that types and effects agree with it, and a reconstruction algorithm proved sound and complete. The translation is shown to preserve types, semantics and reconstruction.
- **Future work named.** The conclusions sketch a denotational semantics that factors the instrumentation out as a monad transformer `TA X = T(X × A)` over the monoid of traces, a coherent semantics with one monad per effect and monad morphisms for effect inclusions, and the open question of a general theory of effects and monads.

## Caveats

The paper covers one concrete effect system (state with regions) on a small call-by-value core with references. It claims, but does not prove, that other effect systems transpose the same way. It is a theory paper with no implementation or performance evaluation, and the denotational and coherent semantics are left as future work. I read the author's TOCL preprint (its header shows placeholder volume/page metadata), not the 1998 ICFP version, which was only available as PostScript from the box.

## Links

- Author PDF (TOCL version, as read): https://homepages.inf.ed.ac.uk/wadler/papers/effectstocl/effectstocl.pdf
- DOI (TOCL 2003): https://doi.org/10.1145/601775.601776
- DOI (ICFP '98 original): https://doi.org/10.1145/289423.289429
