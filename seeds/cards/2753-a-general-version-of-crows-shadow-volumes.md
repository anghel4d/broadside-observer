---
title: "A General Version of Crow's Shadow Volumes"
authors:
  - "Philippe Bergeron"
year: 1986
venue: "IEEE Computer Graphics and Applications 6(9), 17–28, September 1986"
arxiv: null
doi: "10.1109/MCG.1986.276543"
source: "https://my.eng.utah.edu/~cs5610/handouts/crows%20shadow%20volumes.pdf"
version_reviewed: "IEEE CG&A article PDF (12 pages, scan with text layer) hosted as a University of Utah CS 5610 course handout, read in full; IEEE Xplore copy not reachable from the box"
topics:
  - "shadow-volumes"
  - "silhouette-edges"
  - "depth-counting"
  - "nonplanar-polygons"
  - "open-meshes"
  - "eye-in-shadow"
  - "scanline-rendering"
seed_rank: 2753
seed_batch: "archive-2026-11-30"
reviewed: "2026-11-30"
pool: "graphics"
relevance_score: 7
lineage: shadow-volumes
cites:
  - title: "A General Version of Crow's Shadow Volumes"
    url: "https://doi.org/10.1109/MCG.1986.276543"
    year: 1986
    arxiv: null
    doi: "10.1109/MCG.1986.276543"
  - title: "Shadow Algorithms for Computer Graphics"
    url: "https://doi.org/10.1145/965141.563901"
    year: 1977
    arxiv: null
    doi: "10.1145/965141.563901"
  - title: "Casting Curved Shadows on Curved Surfaces"
    url: "https://doi.org/10.1145/965139.807402"
    year: 1978
    arxiv: null
    doi: "10.1145/965139.807402"
  - title: "An Improved Illumination Model for Shaded Display"
    url: "https://doi.org/10.1145/358876.358882"
    year: 1980
    arxiv: null
    doi: "10.1145/358876.358882"
  - title: "Polygon Shadow Generation"
    url: "https://doi.org/10.1145/965139.807403"
    year: 1978
    arxiv: null
    doi: "10.1145/965139.807403"
  - title: "Generating Soft Shadows with a Depth Buffer Algorithm"
    url: "https://doi.org/10.1109/MCG.1984.6429330"
    year: 1984
    arxiv: null
    doi: "10.1109/MCG.1984.6429330"
  - title: "A Procedure for Generation of Three-Dimensional Half-Toned Computer Graphics Presentations"
    url: "https://doi.org/10.1145/362736.362739"
    year: 1970
    arxiv: null
    doi: "10.1145/362736.362739"
see:
  - "1043-shadow-algorithms-for-computer-graphics"
  - "1005-casting-curved-shadows-on-curved-surfaces"
  - "1634-an-improved-illumination-model-for-shaded-display"
---

# A General Version of Crow's Shadow Volumes

## One-sentence takeaway

Bergeron removes the restrictions in Crow's 1977 shadow volumes (closed polyhedra, planar polygons, eye outside every volume) with four additions. Each shadow polygon carries a signed count weight (±2 for a silhouette edge shared by two faces, ±1 for an open boundary edge). Polygons that look twisted from a light get their own parity flag. The eye's starting depth count comes from closing every volume with a cap. Each volume is clipped to its light's sphere of influence. The method was built into a Bouknight scan-line renderer and used on the film *Tony de Peltrie* (SIGGRAPH 85).

## Why it matters here

This is the missing middle of the library's `shadow-volumes` thread, between Crow 1977 (1043) and Everitt & Kilgard 2002 (2718); the 11-26 and 11-28 Archive runs flagged it as the gap (the 1985 Graphics Interface version is only a two-page abstract). Two of its moves are still the hard parts of any volume or silhouette method. The first is counting by edge multiplicity, so open and non-manifold meshes still balance. The second is closing the volume with near and far caps, so the count is right when the eye starts inside a shadow. The second is exactly what z-fail needs. For Anoptic the useful reading is about silhouettes, which radiance cascades and the FMM-for-RC work leave to tracing. The robust silhouette extraction needed there is the same bookkeeping Bergeron sets out for meshes as artists actually build them (open, nonplanar, interpenetrating). That bridge and the z-fail link are this card's reading; the paper predates stencil hardware and z-fail.

## Key ideas

- **Contour edges and the count weight `Nb_C`.** An edge is a contour edge if it bounds an open surface or separates front-facing from back-facing faces (relative to the light). Its shadow polygon adds `Nb_C` to the light's depth count when pierced along the scan: ±2 for a shared edge, ±1 for an unshared one (sign by facing toward the eye). Leaving any volume then restores the count even for open polyhedra, where Crow's ±1 scheme drifts. For closed models the count is exactly twice Crow's.
- **Nonplanar ("L-twisted") polygons.** Project the polygon as seen from light L and test nonadjacent edge pairs for crossing (0, 2 or 5 tests for 3-, 4- and 5-gons). A twisted polygon's shadow polygons flip facing mid-span, so it gets its own shadow volume. A per-(light, polygon) `In_Shadow` parity flag in a small list replaces the facing logic, and edges it shares with neighbours become open edges. A closed polygon always produces an even number of crossings, so a twisted octagon casts an equally twisted but consistent shadow.
- **Eye in shadow.** A back-facing first shadow polygon proves the eye is in shadow, but a front-facing one does not prove it is outside. Bergeron closes each volume with three polygon types: the model's polygons (near end), the extruded sides, and a scaled and translated copy of the model projected to the far end. Each type has its own `Nb_C` rules. One ray from the eye through pixel 1 of scanline 1 then gives `Depth_Count_Start` for every light before scan conversion. Users who know the eye is lit can skip the far caps.
- **Bounded lights.** Each light has position, intensity, `Dec_Begin`, `Light_End` and a falloff exponent. Shadow volumes are truncated to the light's sphere of influence, replacing the ideal curved cut with a simple enclosing volume, which makes many-light night scenes (a city) affordable.
- **Incremental scan-line update.** Shadow polygons enter the active z-list like ordinary polygons but are invisible. Inserting or deleting one behind the visible polygon needs no update. One in front only adjusts the depth count of its parent light. The system was written in Pascal in the DADS animation package on a CDC Cyber 855 and rendered at 2048 × 1536.

## Caveats

This is a scan-line, CPU-era algorithm. Everything in it is about z-list depth counts, not stencil buffers, and none of the GPU robustness issues (near-plane clipping, infinite far plane, w = 0 extrusion) arise. Those come later (2718). The paper says the method does not fix shading anomalies in concave polygons or rotating models, and advises keeping polygons to about six edges or fewer for animated, twisted models. Light shapes are point or parallel; there are no soft shadows (Brotman & Badler 1984 is cited for those). The timing table in the scan is badly OCR'd, so I report no performance numbers. The copy I read is a course handout of the published article, not the IEEE Xplore file.

## Links

- DOI: https://doi.org/10.1109/MCG.1986.276543
- IEEE Xplore: https://ieeexplore.ieee.org/document/4056984/
- PDF (University of Utah CS 5610 handout copy of the article, as read): https://my.eng.utah.edu/~cs5610/handouts/crows%20shadow%20volumes.pdf
