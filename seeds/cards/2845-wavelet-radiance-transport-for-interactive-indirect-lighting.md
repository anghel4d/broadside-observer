---
title: "Wavelet Radiance Transport for Interactive Indirect Lighting"
authors:
  - "Janne Kontkanen"
  - "Emmanuel Turquin"
  - "Nicolas Holzschuch"
  - "François X. Sillion"
year: 2006
venue: "Eurographics Symposium on Rendering 2006 (Rendering Techniques), 161–171"
arxiv: null
doi: "10.2312/EGWR/EGSR06/161-171"
source: "https://diglib.eg.org/bitstreams/22db7437-f3ac-4f82-a3e1-6ebb83e80bb8/download"
version_reviewed: "Eurographics Digital Library PDF (11 pages), read for the introduction, previous work, overview (3), the 4D radiance and 8D operator wavelet bases (4.1–4.2), direct transport operator and refinement oracle (4.3), the Neumann-series global operator (4.4), the run-time component (5.1–5.4), experiments (6, Table 1, Figures 6–9) and conclusions. Texture-synthesis details in 5.4 were skimmed"
topics:
  - "precomputed-radiance-transfer"
  - "wavelets"
  - "hierarchical-radiosity"
  - "global-transport-operator"
  - "neumann-series"
  - "indirect-lighting"
  - "near-field-lighting"
  - "operator-compression"
seed_rank: 2845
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
  - title: "Wavelet Radiosity"
    url: "https://doi.org/10.1145/166117.166146"
    year: 1993
    arxiv: null
    doi: "10.1145/166117.166146"
  - title: "Precomputed Radiance Transfer for Real-Time Rendering in Dynamic, Low-Frequency Lighting Environments"
    url: "https://doi.org/10.1145/566570.566612"
    year: 2002
    arxiv: null
    doi: "10.1145/566570.566612"
  - title: "All-Frequency Shadows Using Non-linear Wavelet Lighting Approximation"
    url: "https://doi.org/10.1145/882262.882280"
    year: 2003
    arxiv: null
    doi: "10.1145/882262.882280"
  - title: "Direct-to-Indirect Transfer for Cinematic Relighting"
    url: "https://doi.org/10.1145/1141911.1141998"
    year: 2006
    arxiv: null
    doi: "10.1145/1141911.1141998"
  - title: "The Irradiance Volume"
    url: "https://doi.org/10.1109/38.656788"
    year: 1998
    arxiv: null
    doi: "10.1109/38.656788"
see:
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
  - "366-precomputed-radiance-transfer"
  - "1528-all-frequency-shadows-using-non-linear-wavelet-lighting-approximation"
  - "451-the-irradiance-volume"
  - "2581-a-meshless-hierarchical-representation-for-light-transport"
---

# Wavelet Radiance Transport for Interactive Indirect Lighting

## One-sentence takeaway

Precompute, for a static scene, the *whole* multi-bounce light transport as one sparse operator in a 4D Haar basis over surface position and direction. A hierarchical-radiosity-style oracle refines each link independently in four sub-spaces (sender/receiver × space/angle) to build the one-bounce operator `T`. A Neumann series `G = I + T + T² + …`, compressed after every product, gives the global operator. At run time, project point/spot lights onto the basis, multiply once by `G`, apply the BRDF and render: about 15 fps for full GI in a maze with movable spotlights after 23 minutes of precomputation.

## Why it matters here

The M2L+RC sketch is, in operator terms, "a hierarchical, compressed far-field transfer operator applied to a projected source". This paper builds that object explicitly and measures what it costs. Useful lessons for Anoptic: (1) **standard (tensor) decomposition** of the operator lets sender and receiver be refined to different depths and avoids push–pull between bounces, so operator–operator products are cheap. That matters if cascades are ever composed as operators instead of re-gathered. (2) Truncating `Tⁿ` after each multiply makes later bounces naturally sparser. (3) Energy-based truncation is not the same as visual quality: their "gathered" operator is less compact for a given error but looks better. The parallels to M2L and RC are my reading. The paper sits in the wavelet-radiosity/PRT tradition and never mentions multipole methods.

## Key ideas

- **Bases.** Haar wavelets. Surface radiance is 4D (2 spatial, 2 angular). Each 2D sub-space uses non-standard refinement, but space and angle are combined with standard refinement so their resolutions are decoupled. The hemisphere goes to the unit square through a cosine-weighted concentric map. The transport operator is 8D and uses the *standard* operator decomposition, following Christensen et al.'s Wavelet Radiance. A "link" groups the 4⁴ = 256 coefficients that share a support, but only what is needed is stored: diffuse–diffuse links carry no angular wavelets, so a link holds 1–256 coefficients.
- **Direct transport operator (one bounce).** Written in incident form so input and output spaces match for products. Links are refined top-down. Coefficients are computed only at the finest level by quasi-Monte Carlo sampling of the kernel, and coarser ones come from a wavelet transform. The oracle may refine any subset of the four sub-spaces (16 options): angular refinement is decided from the BRDFs alone (diffuse is never refined angularly, mutually invisible pairs never), and spatial refinement uses kernel spread times support area against separate sender and receiver thresholds.
- **Global transport operator.** `Tⁿ⁺¹ = Tⁿ T`, each product followed by non-linear compression (dropping coefficients below a threshold), until all coefficients fall below threshold (up to ten iterations in their tests). A final left-multiply by the fine-resolution one-bounce operator acts as a final gather ("gathered GTO").
- **Run time.** Per frame, per light and surface: estimate the needed precision from subtended solid angle times intensity, compute smooth coefficients with visibility from OpenGL occlusion queries, wavelet-transform them, then do a sparse `X = G·E` iterating over the non-zeros of `E`, multiply by a wavelet BRDF, and synthesize textures while skipping angular subtrees that face away from the eye. Only point/spot lights were fast enough to be interactive.
- **Numbers (3 GHz Pentium 4).** Maze scene, a replica of Kristensen et al.'s: 24–74 min of precomputation depending on quality, against their reported 6.5 h on 32 PCs. Table 1: Cornell low 2 min / 60 fps / 1.7 MB; Cornell high 25 min / 25 fps / 6.4 MB; Maze 23 min / 15 fps / 19.7 MB; Maze high 1 h 12 min / 7 fps / 70 MB; a glossy test 1–9 min / 3–8 fps. Uncompressed, the maze needs about 2 M links (about 300 MB at about 150 bytes per link). A 10⁻⁶ threshold gives 400K links (60 MB) and 10⁻⁴ about 10 MB. Precomputation time is dominated by building the one-bounce operator, not by the Neumann series.

## Caveats

This is a finite-element method, with the usual limits the authors name. Basis functions live on parameterized surfaces, so the example scenes are all large quads. BRDFs must be fairly low-frequency. Direct light is projected only onto directionally smooth functions, so direct light on a specular surface is reflected as if diffuse. Geometry is static. The comparison with Kristensen et al. is visual, not numerical. Refinement and compression use two separate thresholds, and the oracle ignores the coupling between spatial and angular resolution (both are listed as future work). For a dynamic RTS world, the precomputed-`G` premise is the part that does not transfer. The basis and oracle design is what does.

## Links

- DOI: https://doi.org/10.2312/EGWR/EGSR06/161-171
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/22db7437-f3ac-4f82-a3e1-6ebb83e80bb8/download
- HAL record (author PDFs): https://inria.hal.science/inria-00379398
