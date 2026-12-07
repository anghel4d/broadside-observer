---
title: "Fast Horizon Computation at All Points of a Terrain with Visibility and Shading Applications"
authors:
  - "A. James Stewart"
year: 1998
venue: "IEEE Transactions on Visualization and Computer Graphics 4(1), 82–93, March 1998"
arxiv: null
doi: "10.1109/2945.675656"
source: "https://research.cs.queensu.ca/home/jstewart/papers/tvcg97.pdf"
version_reviewed: "Author's preprint PDF from his Queen's University paper page (22 pages, marked 'to appear in IEEE TVCG', ©1997 IEEE). The text layer is unreadable (Type 3 fonts), so pages were read as rendered images: the introduction and motivation, background, preliminaries, algorithm overview and data structure, degenerate and narrow-sector handling, running-time results, rendering results and summary. Pages 3 and 12 (part of the motivation and the insertion details) and the tail of the reference list were not read"
topics:
  - "horizon-maps"
  - "terrain"
  - "heightfield"
  - "sky-visibility"
  - "ambient-occlusion"
  - "visibility-culling"
  - "convex-hulls"
  - "computational-geometry"
seed_rank: 2829
seed_batch: "archive-2026-12-08"
reviewed: "2026-12-08"
pool: "graphics"
relevance_score: 7
lineage: ambient-occlusion
cites:
  - title: "Bidirectional Reflection Functions from Surface Bump Maps"
    url: "https://doi.org/10.1145/37402.37434"
    year: 1987
    arxiv: null
    doi: "10.1145/37402.37434"
  - title: "Horizon Mapping: Shadows for Bump-Mapped Surfaces"
    url: "https://doi.org/10.1007/bf01905562"
    year: 1988
    arxiv: null
    doi: "10.1007/bf01905562"
  - title: "Image-Space Horizon-Based Ambient Occlusion"
    url: "https://doi.org/10.1145/1401032.1401061"
    year: 2008
    arxiv: null
    doi: "10.1145/1401032.1401061"
---

# Fast Horizon Computation at All Points of a Terrain with Visibility and Shading Applications

## One-sentence takeaway

The paper computes an *approximate horizon* at every one of the n samples of a terrain heightfield. Each horizon is a ring of s azimuth sectors, and each sector stores the maximum elevation angle of any terrain point inside it. The work is done sector by sector with a sweep and a static binary tree of upper convex hulls, in O(s·n·(log² n + s)) time and O(n log n) space, instead of the O(n²) brute-force method. A 915,800-point terrain takes 2.9 hours where the naive method would have taken about 33 days. The horizons, computed once, then give sky lighting for any sky distribution or sun position, and a conservative visibility test.

## Why it matters here

GRID COMMAND's maps are heightfields, and two things it needs are this paper's two applications. The first is lighting. Per-texel horizon sectors give sky visibility (the terrain-scale cousin of ambient occlusion) and sun shadows for any time of day through a table lookup, with no shadow-map pass, and they only need recomputing when the terrain changes. The second is visibility. A sample is hidden from a viewpoint that lies beyond and below that sample's horizon, and the lower envelope of a group's horizons culls the whole group with one test. That is a cheap, conservative building block for line-of-sight queries and for terrain culling. Within the library it is the world-space, all-points ancestor of screen-space horizon-based AO (401). Its stored per-sector maximum elevation is also a per-point angular occlusion summary, which is close in spirit to a radiance-cascade probe's per-direction intervals for a 2.5D world. The RTS, line-of-sight and RC readings are mine, not the paper's.

## Key ideas

- **Approximate horizon.** For point p, sector i is the wedge of azimuths [2πi/s, 2π(i+1)/s]. Its elevation is the steepest elevation angle from p to any sample inside the wedge, so the horizon is piecewise constant in azimuth. Earlier methods sample only along each sector's centreline: Max's horizon mapping uses 8 directions, and Cabral, Max and Springmeyer (CMS) use 24. Those methods miss thin spikes and under-shadow. This method counts every point in the wedge.
- **The sweep.** For each sector, the terrain is put into a rotated coordinate frame. Points are ordered along two directions perpendicular to the sector's bounding rays, so every point has two indices. Processing in increasing first index guarantees that all points in p's sector are inserted before p is queried.
- **Data structure.** p's candidate set is kept as a *covering set* of upper convex hulls in the vertical plane through the sector's bisector. A complete binary tree with n leaves stores one hull per node, and p's covering set is the set of hulls on its root-to-leaf path. A query takes the steepest tangent from p to those O(log n) hulls. In practice the hulls held fewer than two points on average, so simple sorted arrays beat concatenable queues, which ran out of memory on the largest terrain.
- **Details that matter.** Points on sector boundaries, which are common on grids, are handled by sorting ties consistently. For narrow sectors that miss nearby samples, a few neighbouring samples near the vertex are also checked, CMS-style. With 64 sectors that is only 20 extra samples per point, and on the largest terrain it took 19 minutes, 11% of the run.
- **Measurements.** The implementation is 1,200 lines of C++, run on a 166 MHz Pentium with 64 MB of RAM and 64 sectors. On 100,000 points it took 911 s, against 893 s for CMS and 34,100 s for the naive method. On 915,800 points it took 10,600 s, against 25,800 s for CMS and an extrapolated 2,850,000 s for the naive method. Fitted growth was about n^1.1 for this method, n^1.6 for CMS and n^2.0 for the naive method. Shading uses lookup tables indexed by sector and horizon elevation, with the sky split into 256 elevation bands per sector, and ran at about 3,600 terrain points per second. Horizon-based culling removed 73% of 54,184 triangles and cut render time from 2.44 s to 0.96 s.

## Caveats

These are approximate horizons. A single tall, thin spike sets the elevation of its whole sector, so at low sector counts the method draws shadows that are too dark, where CMS draws none. The author calls this the better trade-off, and both converge as s grows. The terrain is static. The algorithm says nothing about updating horizons after deformation, which matters for destructible RTS terrain. The shading model (Stewart and Langer) is an approximation of diffuse interreflection, not a radiosity solution. The timings are 1990s single-core numbers. The author notes the per-sector loop is trivially parallel, but no parallel version is given. The paper's own pages 3 and 12 were not read.

## Links

- DOI: https://doi.org/10.1109/2945.675656
- PDF (author preprint, as read): https://research.cs.queensu.ca/home/jstewart/papers/tvcg97.pdf
- Author's paper page (PS and PDF, BibTeX): https://research.cs.queensu.ca/home/jstewart/papers/tvcg97.html
