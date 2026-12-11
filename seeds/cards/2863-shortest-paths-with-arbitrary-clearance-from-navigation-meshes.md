---
title: "Shortest Paths with Arbitrary Clearance from Navigation Meshes"
authors:
  - "Marcelo Kallmann"
year: 2010
venue: "Eurographics/ACM SIGGRAPH Symposium on Computer Animation (SCA 2010), 159–168"
arxiv: null
doi: "10.2312/SCA/SCA10/159-168"
source: "https://diglib.eg.org/bitstreams/0e75ed5e-7b60-4228-bc8f-6749ca996af0/download"
version_reviewed: "Eurographics Digital Library PDF (10 pages), read in full: introduction and related work (1–2), CDT background and overview (3), Local Clearance Triangulations, disturbances and the refinement procedure, per-edge clearance storage and departure/arrival tests (4), channel search and its cost metrics (5), the r-funnel algorithm (6), the branch-and-bound global search (7), results with Table 1 (8) and conclusion (9). The accompanying video was not watched"
topics:
  - "pathfinding"
  - "navigation-mesh"
  - "constrained-delaunay-triangulation"
  - "clearance"
  - "funnel-algorithm"
  - "rts-unit-movement"
  - "computational-geometry"
seed_rank: 2863
seed_batch: "archive-2026-12-12"
reviewed: "2026-12-12"
pool: "game-ai"
relevance_score: 8
lineage: pathfinding
cites:
  - title: "Fully Dynamic Constrained Delaunay Triangulations"
    url: "https://doi.org/10.1007/978-3-662-07443-5_15"
    year: 2003
    arxiv: null
    doi: "10.1007/978-3-662-07443-5_15"
  - title: "Computing minimum length paths of a given homotopy class"
    url: "https://doi.org/10.1016/0925-7721(94)90010-8"
    year: 1994
    arxiv: null
    doi: "10.1016/0925-7721(94)90010-8"
  - title: "Euclidean shortest paths in the presence of rectilinear barriers"
    url: "https://doi.org/10.1002/net.3230140304"
    year: 1984
    arxiv: null
    doi: "10.1002/net.3230140304"
  - title: "Efficient Triangulation-Based Pathfinding"
    url: null
    year: 2006
    arxiv: null
    doi: null
see:
  - "2424-efficient-triangulation-based-pathfinding"
  - "281-recast-navigation-detour"
  - "302-simplified-3d-movement-and-pathfinding-using-navigation-mesh"
---

# Shortest Paths with Arbitrary Clearance from Navigation Meshes

## One-sentence takeaway

Kallmann refines a constrained Delaunay triangulation into a *Local Clearance Triangulation* (LCT) — split constraint segments wherever a "disturbance" vertex could make a per-triangle clearance test lie — so that two clearance numbers stored per edge are enough to decide, locally and exactly, whether a disc of *any* radius fits through a corridor; on that mesh an A* over triangles finds a channel in O(n log n), an "r-funnel" (the funnel algorithm with circle-arc turns) gives the locally shortest path of clearance r, and an optional branch-and-bound over competing funnels upgrades it to the global optimum (about 3 ms local vs about 400 ms global on a 63 K-segment map, with paths under 1% longer).

## Why it matters here

GRID COMMAND has units of different sizes moving through the same map, and the usual answers are one navmesh per unit radius or erosion per size class. This paper gives one mesh for all radii, an exact "can this unit get there at all" answer from the same search, and paths made of straight segments plus arcs of radius r around corners — the shape a steering layer wants. It also names a real hazard of the naive approach: on a plain CDT, purely local per-triangle clearance tests can accept a corridor a disc cannot pass (the paper's Figure 7), which is what the LCT refinement prevents. How this compares with the triangle-width computation of the TRA* line in 2424 and with Recast/Detour's corridor handling (281) is worth checking before choosing one. The author's remark that the gap between local and global optimum can vary paths to look more human is a cheap trick for unit variety. The GRID COMMAND mapping is this card's reading.

## Key ideas

- **Traversal clearance.** A path crossing triangle `abc` in via `ab` and out via `bc` has a traversal sector around the shared corner `b`; its clearance `cl(a,b,c)` is the distance from `b` to the nearest constraint crossing that sector (or `min(|ba|, |bc|)` if none). A disc of radius r passes if `2r ≤ cl` (the paper writes `2r < cl` in one place and "greater or equal to 2r" in another) for every traversal of its channel — but only if the mesh has no *disturbances*.
- **Disturbances and LCT refinement.** A vertex `v` next to a corner transition is a disturbance when it projects orthogonally onto `ac`, is not shared by two collinear constraints, and is closer to the constraint `s` on the far side than both the traversal's clearance and its own distance to `c`; such vertices let a too-narrow corridor pass local tests. Each disturbed constraint is split once at a chosen point (the midpoint of the constraint's two intersections with a circle through the disturbance and neighbouring corner vertices) so that the corner and the disturbance both connect to it, and the CDT is updated by flips; repeat until no disturbances remain. The vertex count stays O(n), and in practice few refinements are needed.
- **Storage.** Of the 8 traversals through an edge only 4 can differ, and only 2 per edge need storing (the two with that edge as exit), so the clearance test becomes one comparison per traversal. Extra departure/arrival tests (and a capsule test when both endpoints share a triangle) handle fixed start/goal points.
- **Search.** A* over triangle traversals with marking gives a channel in O(n log n) (the LCT guarantees a thin triangle cannot be the only entrance to two corridors, which makes marking safe). Four cost metrics are compared; the best uses edge points chosen with a visibility test toward the goal, kept r away from edge endpoints, and guarantees straight-line solutions are not missed. No metric can always yield the global optimum, because a triangle may overlap several regions of the start point's shortest-path map.
- **r-funnel and global search.** The funnel keeps concave chains of tangents between radius-r circles in a deque and handles the case where a new circle intrudes into the funnel. Global optimality: expand independent funnel fronts from a priority queue ordered by path length so far, pruning with lower/upper bounds on each funnel section and the current best path length; every time a better path reaches the goal it is returned, so the answer improves progressively.
- **Results (Table 1, averages over 100 random paths; machine not stated).** From 171 to 63,426 input segments: local 0.09–3.11 ms, global 0.22–401.92 ms. On the 63,426-segment world map, 2,198 refinements gave 131,247 LCT triangles, and average lengths were 212.0 (local) vs 210.1 (global).

## Caveats

Planar environments with static obstacles only; dynamic obstacles, non-flat terrain and hierarchies are listed as future work, and the proofs are deferred to an extended version. Timings come without hardware details. Global search grows quickly with junction-rich maps (Figure 15's example needs several improvement rounds), so for many units per frame only the local path is affordable. The clearance test treats agents as discs; formations, turning radii and crowd interaction are out of scope. Whether LCT refinement stays cheap for maps edited at runtime (buildings placed mid-match) is not tested (my reading of the RTS use).

## Links

- DOI: https://doi.org/10.2312/SCA/SCA10/159-168
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/0e75ed5e-7b60-4228-bc8f-6749ca996af0/download
