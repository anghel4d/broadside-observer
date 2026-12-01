---
title: "Radiosity for Dynamic Scenes in Flatland with the Visibility Complex"
authors:
  - "Rachel Orti"
  - "Stéphane Rivière"
  - "Frédo Durand"
  - "Claude Puech"
year: 1996
venue: "Computer Graphics Forum 15(3), 237–248 (Proc. Eurographics '96), August 1996"
arxiv: null
doi: "10.1111/1467-8659.1530237"
source: "https://people.csail.mit.edu/fredo/PUBLI/EG96.pdf"
version_reviewed: "Author PDF (10 pages) from Frédo Durand's MIT publications directory, read in full; also deposited on HAL as inria-00510115"
topics:
  - "radiosity"
  - "flatland"
  - "visibility-complex"
  - "form-factors"
  - "crossed-strings"
  - "discontinuity-meshing"
  - "dynamic-global-illumination"
seed_rank: 2775
seed_batch: "archive-2026-12-02"
reviewed: "2026-12-02"
pool: "graphics"
relevance_score: 8
lineage: goral-radiosity
cites:
  - title: "Radiosity in Flatland"
    url: "https://doi.org/10.1111/1467-8659.1130181"
    year: 1992
    arxiv: null
    doi: "10.1111/1467-8659.1130181"
  - title: "The Visibility Complex"
    url: "https://doi.org/10.1145/160985.161159"
    year: 1993
    arxiv: null
    doi: "10.1145/160985.161159"
  - title: "Global Visibility Algorithms for Illumination Computations"
    url: "https://doi.org/10.1145/166117.166148"
    year: 1993
    arxiv: null
    doi: "10.1145/166117.166148"
  - title: "Incremental Radiosity: An Extension of Progressive Radiosity to an Interactive Image Synthesis System"
    url: "https://doi.org/10.1145/97880.97894"
    year: 1990
    arxiv: null
    doi: "10.1145/97880.97894"
  - title: "Radiosity Redistribution for Dynamic Environments"
    url: "https://doi.org/10.1109/38.56296"
    year: 1990
    arxiv: null
    doi: "10.1109/38.56296"
  - title: "Radiant Heat Transmission (Hottel, in McAdams, Heat Transmission, 3rd ed., ch. 4)"
    year: 1954
    arxiv: null
    doi: null
see:
  - "2774-radiosity-in-flatland"
---

# Radiosity for Dynamic Scenes in Flatland with the Visibility Complex

## One-sentence takeaway

In 2-D, the visibility complex (Pocchiola & Vegter) partitions all maximal free segments by the pair of objects they join. Each face is exactly the set of rays between two mutually visible pieces. Orti, Rivière, Durand and Puech read three things off it: the discontinuity mesh (from its vertices, O(m) once built), the exact 2-D form factors (Hottel's crossed-strings rule evaluated on the face boundary chains), and, when an object moves, the precise set of faces and therefore form factors that must be recomputed.

## Why it matters here

The FMM-for-3D-RC thread rests on "occlusion zeros most M2L pairs; skip boxes that cannot see each other". This paper is that idea made exact in flatland: the data structure *is* the interaction list of mutually visible pairs, and a moving object touches only the faces on its dual lines. Hottel's string rule is also a closed-form, visibility-aware 2-D transfer coefficient. It could serve as an exact reference for 2-D Radiance Cascades interval merging, or for an M2L+RC prototype in Anoptic. Both bridges are this card's reading. The paper is about radiosity, not RC or FMM.

## Key ideas

- **Visibility complex.** Rays are oriented maximal free segments labelled by the objects (Ol, Or) stopping them. Equivalence classes under continuous motion with fixed label give faces (2-D), edges (1-D) and vertices. An edge bounds at most three faces, and a vertex meets four edges and six faces. A face has upper and lower boundary chains between two extremal vertices. The complex is built by an optimal topological sweep in O(m + n log n), with m the visibility-graph size (Ω(n), O(n²)).
- **Crossed-strings form factor.** For two segments Ci, Cj, Fij = (Σ crossed strings − Σ uncrossed strings)/(2Li). It still holds when strings are stretched around obstacles. In the dual, the face's two extremal vertices correspond to the crossed strings and the other chain vertices to the uncrossed ones, so summing segment lengths d(v) over a face's vertices gives its form factor directly.
- **Discontinuity mesh for free.** Extended edges of the complex hitting Ol and Or are exactly the illumination discontinuities. Splitting both objects there induces sub-faces whose form factors are again string sums. Compare Heckbert's O(n³) critical-point search (O(n² log n) with radial sweeps).
- **Dynamic update.** For a moving object O, only "faces related to O" (O in the label, or O's dual lines on the boundary) need work, and a sweep along O's dual lines visits them in time proportional to their number. Within them, "zones of interference" bound which sample pairs to recompute. Every visibility change reduces to one elementary event among three polygon vertices, which creates or destroys one vertex and one face.

## Caveats

2-D polygonal, diffuse scenes only; 3-D is described as work under way. The implementation handled static scenes: the test room (106 complex vertices) was fully recomputed after each move, and the dynamic update algorithm is described but was **not implemented** at publication. No timings against other dynamic-radiosity methods are reported. A 3-D analogue would be a much larger structure, which the paper does not build. The RC/M2L bridges are this card's reading.

## Links

- DOI: https://doi.org/10.1111/1467-8659.1530237
- PDF (author copy, MIT, as read): https://people.csail.mit.edu/fredo/PUBLI/EG96.pdf
- HAL deposit: https://inria.hal.science/inria-00510115
- HAL PDF: https://inria.hal.science/inria-00510115v1/file/EG96.pdf
