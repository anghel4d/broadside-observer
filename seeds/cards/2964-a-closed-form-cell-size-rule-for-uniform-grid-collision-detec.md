---
title: "A Closed-Form Cell-Size Rule for Uniform-Grid Collision Detection"
authors:
  - "Efe Deniz Bağlar"
year: 2026
venue: "Journal of Computer Graphics Techniques (JCGT) Vol. 15, No. 2, pp. 65-84"
arxiv: null
doi: null
source: "https://jcgt.org/published/0015/02/04/"
topics:
  - "ecs-data-oriented-simulation"
  - "vulkan-realtime-rendering"
  - "cellular-automata-falling-sand"
seed_rank: 2964
seed_batch: "craft-2026-12-25"
reviewed: "2026-12-25"
pool: "graphics"
relevance_score: 9
lineage: spatial-hashing
cites: []
see: []
---

# A Closed-Form Cell-Size Rule for Uniform-Grid Collision Detection

## One-sentence takeaway

Modeling uniform-grid broad-phase cost as linear in cell count plus sum of squared cell occupancies yields a closed-form per-frame optimal cell size ℓ from two one-time hardware timing coefficients and the particles' Rényi-2 (correlation) dimension—beating the ubiquitous ℓ = 2r default by up to 29× in sparse 3D scenes.

## Why it matters here

GRID COMMAND's RTS battles constantly shift between sparse spread-out scouting formations, thin choke-point columns, and dense clumped engagements. Hardcoding a uniform-grid cell size to unit diameter 2r wastes huge frame time whenever unit density or spatial dimensionality changes; this closed-form rule lets Anoptic's ECS broad phase adapt every frame at negligible overhead with zero runtime search.

## Key ideas

- Per-frame uniform-grid broad-phase cost is modeled as `aM + bS`, where `M` is the cell count, `S` is the sum of squared cell occupancies (the discrete Rényi-2 / collision quantity), and `(a, b)` are two hardware-specific cost coefficients measured once via a short timing fit.
- Differentiating this cost model yields an explicit closed-form rule for the optimal cell edge length `ℓ*` parameterized by the instantaneous correlation (Rényi-2) dimension of the spatial distribution.
- Re-evaluating `ℓ*` once per frame requires negligible overhead, no trial timings over candidate cell sizes, and no manual per-scene tuning.
- Across eight 2D and five 3D benchmark scenarios (from compact clusters and filaments to space-filling clouds), the rule lands within a few percent of a per-frame oracle.
- The standard `ℓ = 2r` heuristic is up to 29× slower in sparse 3D scenes, and assuming a space-filling uniform distribution costs up to 3.5× on low-dimensional clusters—the exact regime where the correlation-dimension term activates.

## Caveats

- Derived for equal-radius particles in a single uniform grid over a bounded domain; highly heterogeneous unit radii (e.g., tiny infantry alongside huge capital units) still benefit from multi-level or hierarchical grids.
- Requires an initial one-time timing fit per target architecture to calibrate the two hardware constants `(a, b)`.
- Reviewed from the JCGT abstract and introduction (pp. 65–66); full derivation details and GPU vs. CPU calibration scripts should be checked in the PDF before implementation.

## Links

- JCGT page: [A Closed-Form Cell-Size Rule for Uniform-Grid Collision Detection](https://jcgt.org/published/0015/02/04/)
- PDF: https://jcgt.org/published/0015/02/04/paper.pdf
