---
title: "Implicit Visibility and Antiradiance for Interactive Global Illumination"
authors:
  - "Carsten Dachsbacher"
  - "Marc Stamminger"
  - "George Drettakis"
  - "Frédo Durand"
year: 2007
venue: "ACM Transactions on Graphics 26(3), Article 61 (Proc. SIGGRAPH 2007), July 2007"
arxiv: null
doi: "10.1145/1276377.1276453"
source: "https://www-sop.inria.fr/reves/Basilic/2007/DSDD07/ImplicitVisibilityAndAntiradiance.pdf"
version_reviewed: "Author PDF from the INRIA REVES Basilic page (10 pages), read in full for the reformulation, iteration schemes, hierarchy and refinement, GPU passes, results and discussion; the form-factor filtering derivation was skimmed"
topics:
  - "global-illumination"
  - "visibility"
  - "antiradiance"
  - "negative-light"
  - "hierarchical-radiosity"
  - "clustering"
  - "gpu"
  - "directional-discretization"
seed_rank: 2818
seed_batch: "archive-2026-12-06"
reviewed: "2026-12-06"
pool: "graphics"
relevance_score: 8
lineage: hierarchical-radiosity
cites:
  - title: "The Rendering Equation"
    url: "https://doi.org/10.1145/15922.15902"
    year: 1986
    arxiv: null
    doi: "10.1145/15922.15902"
  - title: "A Clustering Algorithm for Radiosity in Complex Environments"
    url: "https://doi.org/10.1145/192161.192277"
    year: 1994
    arxiv: null
    doi: "10.1145/192161.192277"
  - title: "Instant Radiosity"
    url: "https://doi.org/10.1145/258734.258769"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258769"
  - title: "Precomputed Radiance Transfer for Real-Time Rendering in Dynamic, Low-Frequency Lighting Environments"
    url: "https://doi.org/10.1145/566570.566612"
    year: 2002
    arxiv: null
    doi: "10.1145/566570.566612"
  - title: "Real-time Soft Shadows in Dynamic Scenes using Spherical Harmonic Exponentiation"
    url: "https://doi.org/10.1145/1141911.1141982"
    year: 2006
    arxiv: null
    doi: "10.1145/1141911.1141982"
  - title: "Real-time Soft Shadow Mapping by Backprojection"
    url: "https://doi.org/10.2312/EGWR/EGSR06/227-234"
    year: 2006
    arxiv: null
    doi: "10.2312/EGWR/EGSR06/227-234"
  - title: "Rendering Equation Revisited: How to Avoid Explicit Visibility Computations"
    year: 1999
    arxiv: null
    doi: null
  - title: "A Unified Hierarchical Algorithm for Global Illumination with Scattering Volumes and Object Clusters"
    year: 1995
    arxiv: null
    doi: null
  - title: "Dynamic Ambient Occlusion and Indirect Lighting (GPU Gems 2)"
    year: 2005
    arxiv: null
    doi: null
  - title: "Hierarchical Radiosity for Dynamic Environments"
    year: 1997
    arxiv: null
    doi: null
see:
  - "152-the-rendering-equation"
  - "1242-a-clustering-algorithm-for-radiosity-in-complex-environments"
  - "450-instant-radiosity"
  - "366-precomputed-radiance-transfer"
  - "1415-real-time-soft-shadows-in-dynamic-scenes-using-spherical-harmoni"
  - "1517-real-time-soft-shadow-mapping-by-backprojection"
---

# Implicit Visibility and Antiradiance for Interactive Global Illumination

## One-sentence takeaway

The rendering equation is rewritten so that light is propagated between element pairs as if everything else were transparent, and a second directional quantity, antiradiance, is propagated alongside it to cancel the light that leaked through occluders. Visibility then never has to be computed explicitly between pairs; it is resolved by a few local radiance/antiradiance iterations over a clustered hierarchy, which runs interactively on a 2007 GPU for indirect light in dynamic scenes.

## Why it matters here

The Broadside M2L+RC idea (FMM multipole-to-local spliced onto a Radiance Cascades tree) treats light as the *sparse* FMM problem: occlusion zeroes most M2L pairs, and visibility drives hierarchical-radiosity link refinement where a far pair becomes high-rank. This paper is the opposite and complementary design point. Keep the interaction list visibility-free, as dense and as regular as gravity, and pay for occlusion with a second directional field corrected by purely local iterations, about one per layer of depth complexity. For an Anoptic GI prototype that means a choice: prune M2L pairs by visibility (sparse list, harder to build), or run an antiradiance-style unoccluded M2L plus local cancellation (dense list, trivially parallel, extra directional storage and iterations), with direct light handled separately by shadow maps as the paper does. The M2L/RC mapping is my reading. The paper uses hierarchical-radiosity links and directional bins, not multipole expansions.

## Key ideas

- **Reformulation.** With the occluded transport operator G, the unoccluded operator U (which sums over every surface along a ray) and a pass-through operator J, `U = G + GJG + …`. Antiradiance is `A = JGL` and satisfies `A = JU(L − A)` with no G in it. The new system is `L = E + KU(L − A)` and `A = JU(L − A)`, so every pairwise exchange is occlusion-free.
- **Two iteration schemes.** An asymmetric scheme does one radiance step, then antiradiance steps to convergence, and provably converges. A symmetric scheme alternates the two, is not proven to converge, but behaved stably in their tests (more than 300 iterations without divergence) and is better in the first iterations. Visually, fewer than 10 iterations sufficed, and the figures use 3–4 per frame.
- **Hierarchy and refinement.** Spatial and directional finite elements, with patches in a hierarchy and directions in m bins, use links at the appropriate level in the spirit of hierarchical radiosity with clustering. Links are created once on the CPU, starting from the root self-link. An oracle refines a link when the sender spans too large a solid angle for the receiver's bins. Push-pull keeps the hierarchy consistent, and only solids are handled (bidirectional links only between bins both in the positive hemisphere).
- **GPU passes.** A global pass transfers along links and a local pass reflects and creates antiradiance, using textures of exitant intensity, incident radiance and total intensity. Intensities and radiances are 16-bit floats and link data are 32-bit floats. GPU memory stayed under 140 MB for all scenes.
- **Dynamic scenes.** Because pair transport ignores visibility, a moving object only changes its own links' unoccluded form factors, and no search for visibility changes is needed. With bounded motion, a worst-case link mesh is built once. Reported rates are an office at 9 fps with four iterations, an animated character at 7.8 fps, a glossy box (4,550 elements, 177,000 links, 3 iterations) at about 12 fps and a glossy bust at about 6 fps.

## Caveats

This targets low-frequency indirect light. Shadow sharpness is limited by directional resolution (128 bins blur shadows visibly compared with 512), and direct shadows come from shadow maps. The authors list higher memory for directional data, excessive subdivision for dynamic links, no convergence proof for the faster symmetric scheme, and the risk that 3–4 iterations will not suffice in scenes with greater depth complexity. Link creation is a CPU step needing global scene access. It inherits hierarchical radiosity's refinement and meshing difficulties. Transparent surfaces would need separate J and K data. Timings are on 2007 hardware. The M2L+RC bridge is my reading, not the authors'.

## Links

- DOI: https://doi.org/10.1145/1276377.1276453
- PDF (INRIA REVES Basilic, as read): https://www-sop.inria.fr/reves/Basilic/2007/DSDD07/ImplicitVisibilityAndAntiradiance.pdf
