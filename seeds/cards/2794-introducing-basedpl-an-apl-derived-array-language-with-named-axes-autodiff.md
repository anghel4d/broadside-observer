---
title: "Introducing BasedPL (an APL-derived array language with named axes, autodiff and fused kernels)"
authors:
  - "Jeremy Howard"
year: 2026
venue: "bpl.fast.ai blog (Answer.AI), 2 Dec 2026; AnswerDotAI/basedpl (Apache-2.0)"
arxiv: null
doi: null
source: "https://bpl.fast.ai/blog/introducing-basedpl.html"
version_reviewed: "web 2026-12-02 (announcement plus Performance and Computational foundations pages, fetched 2026-12-03)"
topics:
  - "array-languages"
  - "apl"
  - "bqn"
  - "named-axes"
  - "kernel-fusion"
  - "lazy-evaluation"
  - "automatic-differentiation"
  - "static-vs-dynamic-kinds"
seed_rank: 2794
seed_batch: "craft-2026-12-03"
reviewed: "2026-12-03"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "Introducing BasedPL"
    url: "https://bpl.fast.ai/blog/introducing-basedpl.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "BasedPL: Performance"
    url: "https://bpl.fast.ai/performance.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "BasedPL: Computational foundations"
    url: "https://bpl.fast.ai/foundations.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "AnswerDotAI/basedpl (GitHub repository)"
    url: "https://github.com/AnswerDotAI/basedpl"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2619-formalizing-einsum-with-named-tensor-notation"
  - "1002-futhark-purely-functional-gpu-programming"
---

# Introducing BasedPL (an APL-derived array language with named axes, autodiff and fused kernels)

## One-sentence takeaway

BasedPL keeps APL glyphs and right-to-left evaluation, sits on BQN's based array model and leading-axis semantics with 0-origin indexing, and fixes the day-to-day traps. Bracket lists `[a b c]` replace stranding guards like `⊢`. *Named axes* pair by name instead of position, which fixes silent batch/feature broadcast bugs. Index notation contracts along named axes without materializing the product grid, and `∂` is a primitive operator for forward and reverse AD. Large elementwise chains are deferred and fused into cache-sized single-pass blocks, JIT-compiled in under a millisecond when eligible, and `•explain` reports what fused.

## Why it matters here

ano is a columnar query language with BQN twins and kdb+/q DNA. BasedPL is a fresh, documented data point on three design questions ano has to answer. (1) **Named axes as the join key.** Pairing by name ("NY"⌷ on string-keyed axes, `r+bias` aligning on `"o"`) is close to ano's relational hops over named columns, and the doc explains exactly which broadcast bug it removes. (2) **When to defer.** Calls producing ≥65,536 items return pending values. Only calls that "can't fail and whose result type doesn't depend on item values" may wait, which is a crisp, implementable fusion-eligibility rule. (3) **Static versus dynamic kinds.** Under static kinds every result type follows from argument types, so more calls fuse (e.g. `⌊` joins a `×⌊+/` group). Under dynamic kinds integers widen and `√¯4` goes complex. That is the same tension ano faces between interactive q-style use and engine-speed queries. The `•explain` introspection is also worth copying. The mappings to ano are my reading.

## Key ideas

- **Notation.** `[1 2◇3 4]` builds higher-rank arrays. Spaces separate runs that evaluate before neighbours, so train structure is visible. Negative positions count from the end, and selection `⌷` is an ordinary function that also works on string-keyed axes.
- **Fusion engine.** Pending values retain a typed Program and its inputs. Reading one gathers compatible programs into block stages that read each input once. "A chain of arithmetic that ends in a reduction takes about as long as copying its data once." Fused groups and reassociated reductions may differ in last bits, infinities, NaNs and signed zeros.
- **Numeric domains.** Ordinary integers use machine arithmetic and wrap at max width. Exact rationals and big integers live in an explicit `ᵣ` domain and are never auto-promoted. Real-only forms (`√ₐ`, `*ₐ`, …) have value-independent result kinds, so they can fuse even under dynamic kinds.
- **One function core.** Glyph calls, trains and dfns reach the same primitives. Forward AD, reverse AD (tape plus transpose) and batching intercept primitive calls through tagged transformation levels and fall back to ordinary evaluation when unsupported. Python is just another front end.
- **Delivery.** Rust kernels via `rustymath`, a standalone binary, a Python package with a Jupyter kernel, and a WebAssembly playground.

## Caveats

This is a language launch from the authors, not a paper. There are no benchmark numbers against CBQN, Dyalog, J or NumPy in the pages I read; the performance doc describes mechanisms, not measurements. The repository dates from Sep 2026 with a small following (23 stars at review). The blog's "simple, consistent" claims are design goals. Auto-fusion is CPU-side only, with no GPU back end mentioned. I read the announcement and the Performance and Computational-foundations pages and did not run the playground.

## Links

- Announcement: https://bpl.fast.ai/blog/introducing-basedpl.html
- Performance: https://bpl.fast.ai/performance.html
- Computational foundations: https://bpl.fast.ai/foundations.html
- Language principles: https://bpl.fast.ai/principles.html
- Repository: https://github.com/AnswerDotAI/basedpl
