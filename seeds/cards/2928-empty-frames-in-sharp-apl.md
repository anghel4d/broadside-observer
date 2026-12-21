---
title: "Empty Frames in SHARP APL"
authors:
  - "Roland H. Pesch"
year: 1986
venue: "ACM SIGAPL APL Quote Quad 16(4), pp. 17–20"
arxiv: null
doi: "10.1145/22008.22011"
source: "https://www.jsoftware.com/papers/EmptyFrames1.htm"
version_reviewed: "jsoftware.com HTML reconstruction (frameset content page EmptyFrames1.htm), read in full: introduction, recapitulation of earlier attempts (prototypes, shape expressions, surrogate arguments via an operator calculus, overtake), comparison and extension, nil use with surrogate arguments (nil, no nils in results, how nils are used, required domain extensions), conclusion and references"
topics:
  - "apl"
  - "rank-operator"
  - "empty-arrays"
  - "array-languages"
  - "language-design"
seed_rank: 2928
seed_batch: "archive-2026-12-22"
reviewed: "2026-12-22"
pool: "languages"
relevance_score: 8
lineage: rank-polymorphism
cites:
  - title: "A Dictionary of the APL Language (Draft 5)"
    url: null
    year: 1985
    arxiv: null
    doi: null
see:
  - "1045-rank-and-uniformity"
  - "926-the-semantics-of-rank-polymorphism"
  - "1838-compilation-and-delayed-evaluation-in-apl"
---

# Empty Frames in SHARP APL

## One-sentence takeaway

When the rank operator applies a function to the cells of an array whose frame contains a zero there are no cells to run, so the result cell shape is unknown; Pesch argues SHARP APL should run the function once on a surrogate cell made entirely of nils, a value that pushes shape through every primitive and derived function but never shows up in a result.

## Why it matters here

ano's rank-polymorphic core has to answer the empty-frame question for every primitive and every user-defined or derived function, and the usual hacks (prototypes, per-primitive fill functions, shape annotations) break down for derived functions. This short note is the design-space survey behind the "uniform functions" idea that Hui's Rank and Uniformity (1045) later formalized, and it pairs with the 2019 semantics (926). The criterion is a good one to adopt: a solution must apply to derived functions with no new per-function part. These ano bridges are mine, not the paper's.

## Key ideas

- **The problem.** The rule "result shape = frame, catenated with the shape from applying the verb to each cell" fails when the frame has a zero. Example: `,⍤2 (n,4 5)⍴⎕av` should give shape `n,20`, but SHARP APL through release 17 gave shape `0` instead of `0 20` when `n` is 0, and field users kept filing that as a bug.
- **Rejected approaches.** *Prototypes* (More, APL2) do not solve it. *Shape expressions* attached to each function only work for "uniform" functions, whose result shapes depend only on argument shapes, and fail for cases like `2↑⍤0 ⍳n`. An *operator calculus* of per-function surrogate parts covers all primitives but not derived functions (e.g. `÷⍤+`). *Overtake* (build the surrogate from the array's fill) works for derived functions but not all primitives, since `÷⍳0` would raise a domain error.
- **Nil surrogates.** Nil is a scalar of its own type. Any primitive given a cell outside its domain returns nil cells. The surrogate cell is always an array of the required shape made entirely of nils. Because empty-frame results are always empty, no nil ever appears in a user-visible result, so implementing this does not require APL to have a nil representation.
- **Domain extensions.** Most structural and scalar functions extend to nils automatically. Some need explicit rules: many treat nil as 0 (all the left-argument cases, monadic `⍳`, dyadic `⍕`). Grade on any nil gives an all-nil result whose length matches the leading axis, `⍕` shows nil as a blank, `⌹` keeps its shape rule `⌽⍴⍵`, and `⍎`/`⌶` treat nil like `''`.
- **Fill handled too.** Surrogate cells carry the fill of the original argument, so the surrogate approach stays consistent with fill semantics.

## Caveats

This is a short design note (four pages in APL Quote Quad), not an implemented or evaluated system. The conclusion admits that extending it to user-defined functions depends on other extensions (heterogeneous arrays, operators on defined functions, a user-accessible nil). The function still runs once on the surrogate even when there are no cells, which matters for side-effecting functions. The read was of the jsoftware HTML reconstruction, not the original typeset pages.

## Links

- HTML (jsoftware.com papers archive, as read): https://www.jsoftware.com/papers/EmptyFrames1.htm
- Frameset entry page: https://www.jsoftware.com/papers/EmptyFrames.htm
- DOI: https://doi.org/10.1145/22008.22011
