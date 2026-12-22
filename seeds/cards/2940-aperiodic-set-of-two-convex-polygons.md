---
title: "An Aperiodic Set of Two Convex Polygons"
authors:
  - "Andrew Bayly"
year: 2026
venue: "arXiv preprint (math.CO), 21 Dec 2026"
arxiv: "2612.35182"
doi: null
source: "https://arxiv.org/abs/2612.35182"
version_reviewed: "v1: abstract, introduction, tile construction, AI declaration; the case analysis (Sections 3-6) not checked"
topics:
  - "aperiodic-tiling"
  - "monotile"
  - "convex-polygons"
  - "discrete-geometry"
seed_rank: 2940
seed_batch: "curiosity-2026-12-23"
reviewed: "2026-12-23"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "An aperiodic set of two convex polygons (earlier computer-assisted version)"
    url: "https://doi.org/10.5281/zenodo.23845916"
    year: 2026
    arxiv: null
    doi: null
see: []
---

# An Aperiodic Set of Two Convex Polygons

## One-sentence takeaway

A convex pentagon and a convex heptagon, with no matching rules, tile the plane only non-periodically, giving a two-tile answer to a question recorded by Croft, Falconer and Guy.

## Why it's lovely

The smallest such sets the author knew of had three tiles (Ammann, from the Penrose rhombs). The trick is pleasingly direct: cut the Smith-Myers-Kaplan-Goodman-Strauss Tile(4,3) monotile into four pentagons and one heptagon so that angles and side lengths alone force the pieces back together. The bridge (mine): local edge constraints forcing a global structure is the same game as adjacency rules in procedural tile generation.

## Key ideas

- Tile(4,3) is cut into four copies of a convex pentagon and one convex heptagon.
- Every tiling by the two polygons groups uniquely into copies of Tile(4,3), so aperiodicity is inherited from the monotile.
- Both tiles occur in both orientations (reflected copies are used).
- The author expects, but does not claim, infinitely many such pairs.
- If Rao's announced computer-assisted classification of convex pentagons holds, no single convex polygon is aperiodic, so two would be optimal.

## Caveats

Unrefereed single-author preprint. The author states Claude proposed the main lines of the proof and drafted text and figures; the author checked it. Optimality depends on an announced result. The paper notes an independent geometric argument by Elkin. The procedural-generation bridge is mine.

## Links

- arXiv: https://arxiv.org/abs/2612.35182
- PDF: https://arxiv.org/pdf/2612.35182
- Earlier version (Zenodo): https://doi.org/10.5281/zenodo.23845916
