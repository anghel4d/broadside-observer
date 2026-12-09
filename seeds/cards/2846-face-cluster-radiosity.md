---
title: "Face Cluster Radiosity"
authors:
  - "Andrew J. Willmott"
  - "Paul S. Heckbert"
  - "Michael Garland"
year: 1999
venue: "Rendering Techniques '99 (10th Eurographics Workshop on Rendering), 293–304"
arxiv: null
doi: "10.2312/EGWR/EGWR99/293-304"
source: "https://diglib.eg.org/bitstreams/899d3edf-3147-4148-a2ae-3ea0574e92b3/download"
version_reviewed: "Eurographics Digital Library PDF (10 pages), read in full: introduction, hierarchical radiosity and clustering review (2), face cluster hierarchies (3.1), notation and vector-based radiosity (3.2–3.3, Eqs. 2–8), algorithm and pseudocode (3.4), transfer and error estimation (3.5), implementation (3.6), results (4.1–4.4, Figures 7–9) and conclusions"
topics:
  - "hierarchical-radiosity"
  - "clustering"
  - "face-clustering"
  - "multiresolution-meshes"
  - "vector-irradiance"
  - "power-vector"
  - "sublinear-algorithms"
  - "global-illumination"
seed_rank: 2846
seed_batch: "archive-2026-12-10"
reviewed: "2026-12-10"
pool: "graphics"
relevance_score: 7
lineage: hierarchical-radiosity
cites:
  - title: "A Rapid Hierarchical Radiosity Algorithm"
    url: "https://doi.org/10.1145/122718.122740"
    year: 1991
    arxiv: null
    doi: "10.1145/122718.122740"
  - title: "A Clustering Algorithm for Radiosity in Complex Environments"
    url: "https://doi.org/10.1145/192161.192277"
    year: 1994
    arxiv: null
    doi: "10.1145/192161.192277"
  - title: "Clustering for Glossy Global Illumination"
    url: "https://doi.org/10.1145/237748.237749"
    year: 1997
    arxiv: null
    doi: "10.1145/237748.237749"
  - title: "Surface Simplification Using Quadric Error Metrics"
    url: "https://doi.org/10.1145/258734.258849"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258849"
  - title: "Textures and Radiosity: Controlling Emission and Reflection with Texture Maps"
    url: "https://doi.org/10.1145/192161.192171"
    year: 1994
    arxiv: null
    doi: "10.1145/192161.192171"
  - title: "The Irradiance Jacobian for Partially Occluded Polyhedral Sources"
    url: "https://doi.org/10.1145/192161.192250"
    year: 1994
    arxiv: null
    doi: "10.1145/192161.192250"
  - title: "The Irradiance Volume"
    url: "https://doi.org/10.1109/38.656788"
    year: 1998
    arxiv: null
    doi: "10.1109/38.656788"
see:
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
  - "1242-a-clustering-algorithm-for-radiosity-in-complex-environments"
  - "373-surface-simplification-using-quadric-error-metrics"
  - "451-the-irradiance-volume"
---

# Face Cluster Radiosity

## One-sentence takeaway

Replace the volume clusters of hierarchical radiosity with a precomputed *face-cluster* hierarchy (adjacent triangles with similar normals, merged by a dual of Garland–Heckbert quadric simplification), and carry light between clusters as two 3-vectors: an irradiance vector `E` at the receiver and a power vector `P = Σ n̂_j A_j b_j` at the source, linked by `E = −v m mᵀ P` with `m = r̂/(πr²)`. Light no longer has to be pushed to the leaves during solution, so the solver touches only the coarse top of each hierarchy. On their tests, solve time and memory stay flat as input polygon count grows, and a 2.7-million-polygon museum is solved in under two minutes in 120 MB.

## Why it matters here

The power vector is a first-order "multipole moment" of a cluster of diffuse emitters (total power plus dominant direction), and the irradiance vector is the matching first-order local expansion at the receiver: 3 numbers instead of 1, enough to remove faceting on curved clusters. That is the cheapest possible M2L-style far-field transfer for diffuse light and a natural baseline before spending SH coefficients per probe in M2L+RC. The other transferable idea for Anoptic and the RTS: **build the hierarchy from the mesh (normal-coherent face clusters), not from space (octree boxes)**, so the coarse levels are good emitters and receivers and the fine levels can stay paged out. The moment and expansion reading is mine. The paper calls the irradiance vector Arvo's and presents the formulas as a generalization of hierarchical radiosity push–pull.

## Key ideas

- **Why volume clusters hurt.** Hierarchical radiosity costs O(k² + n) for k input polygons because of the initial links. Volume clustering (Smits, Sillion, Christensen) cuts links to linear but must push light down to the leaves on every iteration (alpha links, or Sillion/Christensen's directional point clusters), so the working set is at least linear in input polygons and thrashes on huge scenes. Beta links (just summing) are fast but inaccurate.
- **Face clusters.** Iteratively merge topologically connected faces, using quadrics of the face *normal* (`nᵀAn + 2bᵀn + c`) to fit a best plane, plus a shape term that keeps clusters roughly circular. The geometry is not changed, only grouped. Each node stores a PCA-oriented bounding box and the sum of area-weighted normals `S_i = Σ A_j n̂_j`. Hierarchies depend only on geometry and are built offline once per model (1–600 s per model in their scene, 1500 s total).
- **Vector radiosity.** Assume the sources in a cluster are close together and far from the receiver, and that pairs are intervisible. Then `E_i ≈ n̂_iᵀ (−r̂r̂ᵀ/(πr²)) v Σ n̂_j A_j b_j`. Push irradiance vectors down and pull power vectors up (summed, not averaged, since P is already area-weighted). At leaves `P_j = S_j(ρ_j Ŝ_jᵀ E_j + e_j)`, with dot products clipped at zero. RGB keeps three E/P pairs. The transport vector `m` is wavelength-independent and stored per link (3 reals per link instead of 1, and 9 reals per element instead of 3).
- **Error and refinement.** Transfer and its error are estimated together from a fixed number of samples on source and receiver (fractional visibility and upper/lower bounds), using a BFA-weighted L1 metric. The epsilon is lowered for partly occluded links to favour shadow boundaries.
- **Results (195 MHz R10000, 1 GB).** On a museum scene re-simplified to varying polygon counts, face cluster radiosity's time and memory stayed roughly constant (about 100 MB resident). Hierarchical radiosity with volume clustering grew super-linearly (about Θ(k log k)), and progressive radiosity was worst-case Θ(k²). Full 2.7 M-polygon museum: 56 s solve, 53 s post-process, which neither baseline could run on that machine. A 108K-triangle dragon took 707 s with volume clustering against 8 s with vector face clusters (7 s scalar, but faceted).

## Caveats

Diffuse only. The vector form captures only coarse directional variation, and the authors list a directional generalization for non-diffuse scenes as future work. Each connected surface gets its own tree, so space-filling or fragmented geometry (trees, pebble piles) falls back to volume clustering. Approximations can show "cluster artifacts", and a full error analysis is left open. Accuracy against a reference is not measured ("difficulty in generating a reference solution"), so comparisons are by eye. Hierarchy building is O(k²) in their implementation. The abstract's "one million polygons" and the body's 2.7 M museum are both from the paper.

## Links

- DOI: https://doi.org/10.2312/EGWR/EGWR99/293-304
- Springer DOI: https://doi.org/10.1007/978-3-7091-6809-7_26
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/899d3edf-3147-4148-a2ae-3ea0574e92b3/download
- Author page (CMU): https://www.cs.cmu.edu/~ajw/paper/fcr-eg99/
