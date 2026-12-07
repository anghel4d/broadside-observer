---
title: "Fast and Accurate Hierarchical Radiosity Using Global Visibility"
authors:
  - "Frédo Durand"
  - "George Drettakis"
  - "Claude Puech"
year: 1999
venue: "ACM Transactions on Graphics 18(2), 128–170, April 1999"
arxiv: null
doi: "10.1145/318009.318012"
source: "https://people.csail.mit.edu/fredo/TOG/tog.pdf"
version_reviewed: "Author PDF from Durand's MIT page (40 pages), read for the introduction, skeleton extensions (2.1), the algorithm outline and link data structures (4), link refinement and visibility updates (5), the refinement criterion (6.4), implementation and results (7), limitations (8.1) and the conclusion. The hierarchical-triangulation reconstruction (3.2) and degeneracy handling (2.2, 5.5) were skimmed"
topics:
  - "hierarchical-radiosity"
  - "global-visibility"
  - "visibility-skeleton"
  - "link-refinement"
  - "discontinuity-meshing"
  - "form-factors"
  - "perceptual-metrics"
  - "global-illumination"
seed_rank: 2830
seed_batch: "archive-2026-12-08"
reviewed: "2026-12-08"
pool: "graphics"
relevance_score: 8
lineage: hierarchical-radiosity
cites:
  - title: "A Rapid Hierarchical Radiosity Algorithm"
    url: "https://doi.org/10.1145/122718.122740"
    year: 1991
    arxiv: null
    doi: "10.1145/122718.122740"
  - title: "The Visibility Skeleton: A Powerful and Efficient Multi-Purpose Global Visibility Tool"
    url: "https://doi.org/10.1145/258734.258785"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258785"
  - title: "Primitives for the Manipulation of General Subdivisions and the Computation of Voronoi Diagrams"
    url: "https://doi.org/10.1145/282918.282923"
    year: 1985
    arxiv: null
    doi: "10.1145/282918.282923"
  - title: "Metropolis Light Transport"
    url: "https://doi.org/10.1145/258734.258775"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258775"
  - title: "Global Illumination using Photon Maps"
    url: "https://graphics.stanford.edu/~henrik/papers/ewr7/ewr7.html"
    year: 1996
    arxiv: null
    doi: null
see:
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
  - "1358-primitives-for-the-manipulation-of-general-subdivisions-and-th"
  - "372-metropolis-light-transport"
  - "374-global-illumination-using-photon-maps"
---

# Fast and Accurate Hierarchical Radiosity Using Global Visibility

## One-sentence takeaway

The paper drives hierarchical radiosity with an exact global visibility structure, the extended Visibility Skeleton, instead of ray-sampled visibility. Every vertex gets exact point-to-polygon form factors, and every polygon–polygon link carries its blockers and visual events. That lets a perceptual *visibility oracle* decide whether to refine a link by estimating, for each blocker, how much light it removes ("shadow amount") and how sharp its shadow is. Subdivision follows only the discontinuities that matter, for direct and indirect light alike. The result is sharp, view-independent shadows in scenes with many lights or mostly indirect light, at a high memory cost.

## Why it matters here

The M2L+RC sketch has a single extra rule beyond plain FMM: when visibility makes a far source–receiver pair high-rank, refine that link, as hierarchical radiosity does, or accept soft far shadows. This paper is the most worked-out version of that rule. Its oracle splits a link only when (a) the unoccluded transfer is large enough to see, (b) some blocker removes a visible fraction of it, and (c) the resulting penumbra is sharper than the receiver element. Translated to M2L+RC, a far-field interaction would be split into children only when its blockers would cast a sharp shadow inside the receiver cell; otherwise one coarse transfer is used. Read it as the counterpart to 2818 (antiradiance), which keeps the interaction list visibility-free and corrects leaks locally. Between them they bracket the design space. It was also the 12-06 archive hand-off's first pick. The M2L+RC mapping is my reading; the paper works with polygons and links, not multipole expansions.

## Key ideas

- **Skeleton extensions.** The original Visibility Skeleton stored its arcs in an n² array that was more than 95% empty. The array was replaced with balanced search trees: each polygon and each vertex keeps the set of arcs to each other polygon it sees, a structure the authors relate to hierarchical-radiosity links. That saved about 30% of memory on average, at an O(log n) access cost they did not notice in practice, and memory grew roughly linearly on scenes made of 2, 4 and 8 copies of a room. View updates also let new vertices created by subdivision get exact visibility.
- **Two link types.** *Point–polygon links*, stored at vertices, hold an exact form factor plus the skeleton arcs (visual events) between that point and the source, and are used to gather radiosity at vertices. *Polygon–polygon links* drive refinement decisions and carry visibility down the hierarchy. Initial links come straight from the skeleton, so only links between mutually visible polygons are ever created.
- **Loop.** Build the skeleton, run three gather and push–pull passes, then insert the light sources' illumination maxima into large receivers. After that, repeat four steps: subdivide polygons, refine links, gather at vertices, push–pull. Radiosity is stored as differences on a hierarchy of embedded constrained Delaunay triangulations (a "lazy wavelet" scheme), so reconstruction is linear and leaves stay consistent.
- **Refinement oracle.** The radiometric test compares the unoccluded form factor at the patch centre and edge midpoints with the linear interpolation, through a perceptual threshold. The visibility test runs in three steps: a disk–disk estimate of the unoccluded transfer, a "shadow amount" from each blocker's projected size on the source, and a "shadow sharpness" check of the penumbra width against the receiver size. Discontinuity curves are inserted only where this says they are visible. In the Desk scene, only about 40% of the direct-light discontinuities were needed.
- **Results.** Timings are on a 195 MHz R10000 Onyx2. Desk (444 polygons): 4 min, 40/200 MB, 378K links, 46K triangles. Many Lights (492 polygons): 10 min 23 s, 365 MB, 1.55M links. Indirect bedroom (534 polygons): 11 min 10 s, 400 MB. Village (312 polygons): 1 min 28 s, 43 MB. Most of the time goes to visibility updates: on Desk's last iteration, refinement took 15 s, visibility updates 64 s and gather/push–pull 2.5 s. Replacing exact form factors with ray casting needed at least 64 rays per form factor to approach the same quality, and produced visible artifacts on the thin discontinuity triangles.

## Caveats

The authors name two main limitations. Memory is high and the skeleton can grow quadratically with polygon count (400 MB for about 500 polygons). Numerical robustness suffers when many visual events coincide during subdivision. Scenes are small, static and diffuse, solutions take minutes, and nothing here is real-time or dynamic. Exact global visibility is the opposite of what a GPU M2L+RC prototype would build. What transfers is the shape of the refinement oracle, not the skeleton. The proposed fixes (lazy or on-demand skeleton construction, divide and conquer, clustering) are listed as future work.

## Links

- DOI: https://doi.org/10.1145/318009.318012
- PDF (author copy, as read): https://people.csail.mit.edu/fredo/TOG/tog.pdf
