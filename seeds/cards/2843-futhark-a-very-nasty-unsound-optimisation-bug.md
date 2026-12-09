---
title: "A very nasty unsound optimisation bug (Futhark: size facts, safety-check certificates and dead-code elimination)"
authors:
  - "Troels Henriksen"
year: 2026
venue: "Futhark developer blog, 8 Dec 2026"
arxiv: null
doi: null
source: "https://futhark-lang.org/blog/2026-12-08-a-very-nasty-soundness-bug.html"
version_reviewed: "web, as fetched 2026-12-09"
topics:
  - "array-languages"
  - "compiler-soundness"
  - "bounds-checking"
  - "safety-checks"
  - "dead-code-elimination"
  - "size-types"
  - "ir-design"
seed_rank: 2843
seed_batch: "craft-2026-12-09"
reviewed: "2026-12-09"
pool: "languages"
relevance_score: 7
lineage: array-languages
cites:
  - title: "Bounds checking (Futhark blog, 2020)"
    url: "https://futhark-lang.org/blog/2020-07-13-bounds-checking.html"
    year: 2020
    arxiv: null
    doi: null
  - title: "On nontermination (Futhark blog, 2023)"
    url: "https://futhark-lang.org/blog/2023-03-17-on-nontermination.html"
    year: 2023
    arxiv: null
    doi: null
  - title: "Fixing failure handling in parallel code (Futhark blog, 2026)"
    url: "https://futhark-lang.org/blog/2026-11-14-fixing-failure-handling.html"
    year: 2026
    arxiv: null
    doi: null
  - title: "Boolean Blindness (Robert Harper)"
    url: "https://existentialtype.wordpress.com/2011/03/15/boolean-blindness/"
    year: 2011
    arxiv: null
    doi: null
---

# A very nasty unsound optimisation bug (Futhark: size facts, safety-check certificates and dead-code elimination)

## One-sentence takeaway

Futhark's simplifier marked variables as "sizes" because some array of type `[n]t` is in scope, and used that to drop `n >= 0` from bounds checks. Combined with two individually sound rewrites (`length xs` → `n`, then DCE of the now-unused `iota n` together with the `assert (n >= 0)` it depended on), this let a negative `n` reach `arr[n]` unchecked. The cause is that the fact "n is non-negative" was used without recording a dependency on the statement that actually established it. The short-term fix is to remove size-based reasoning entirely.

## Why it matters here

ano is an array language whose compiler will make exactly these moves: shape facts drive bounds-check elimination, and the simplifier is a soup of local rewrites plus DCE. Futhark already does the "right" thing structurally. Safety checks are explicit `assert`s returning unit *certificates*, and guarded statements carry artificial dependencies on them so they cannot be reordered or deleted. Yet one bit in the symbol table ("this is a size") bypassed that machinery. The lesson for ano's IR is concrete: any fact used to weaken a check must carry provenance in the dependency graph, or be justified by something that cannot be eliminated (an entry-point parameter's size, say). Checks should be optimised in a dedicated pass, not by the general simplifier. It also gives us a ready-made regression test, the four-line program in the post.

## Key ideas

- **The setup.** `let xs : [n]i64 = iota n` (requires n ≥ 0) and `let y = arr[n]` (requires 0 ≤ n < length arr) become `assert`s with certificates: `xs<n_nonneg>`, `y<in_bounds>`.
- **The chain of sound-looking rewrites.** (1) Since `xs : [n]i64` is in scope, n must be non-negative, so `in_bounds` is weakened to `assert (n < length arr)`. (2) `length xs` → `n`. (3) `xs` is now dead, so `iota n` and `assert (n >= 0)` are removed. The result has no lower-bound check: "uncontrolled out-of-bounds access".
- **Root cause.** The weakened assertion is equivalent to the original only if something else ensured n ≥ 0, "but nothing records this". Even without DCE, nothing forced `arr[n]` to run after the non-negativity check.
- **Why it existed.** The optimisation probably targeted redundant non-zero/non-negative checks on variables that are obviously array sizes. "Far more Futhark development effort goes into making correct programs go fast than to make incorrect programs fail reliably."
- **Fix options weighed.** Remove size classification (done for now). Trust only entry-point parameter sizes, not inlinable functions. Track certificate provenance, which suffers from *boolean blindness*: a certificate says only that some boolean held. Add an artificial dependency on `iota n`, which pins dead code, and for multiple witnesses would need "set dependencies". Or write a dedicated safety-check optimisation pass, which the author thinks is the real fix.

## Caveats

This is a short post-mortem on one compiler, written the day the bug was found. It gives no measurements of what removing the optimisation costs, no list of affected releases, and no link to a specific commit or issue. Users can still disable checks with `#[unsafe]`. The generalisation to ano is my inference.

## Links

- Blog post (HTML): https://futhark-lang.org/blog/2026-12-08-a-very-nasty-soundness-bug.html
- Earlier post on Futhark bounds checking: https://futhark-lang.org/blog/2020-07-13-bounds-checking.html
- Earlier post on failure handling in parallel code: https://futhark-lang.org/blog/2026-11-14-fixing-failure-handling.html
- Futhark compiler repository: https://github.com/diku-dk/futhark
