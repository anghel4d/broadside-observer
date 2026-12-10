---
title: "A N log^2 N Radiosity Method for Global Illumination with Provably Convergent Negative-Light Occlusion"
authors:
  - "Tim Griesbach"
  - "Carsten Burstedde"
year: 2026
venue: "arXiv preprint, cs.GR, v1 9 Dec 2026 (first announced in the Thu 10 Dec 2026 listing); Institute for Numerical Simulation, University of Bonn"
arxiv: "2612.14693"
doi: null
source: "https://arxiv.org/abs/2612.14693"
version_reviewed: "arXiv v1 PDF (66 pages including appendices and references) read 2026-12-10: abstract, introduction, contributions and related work (1–1.2), the negative-light reformulation and discrete antiradiosity operator, the occlusion-free FMM + ACA pass and admissibility condition (3.1), the frustum-based and QMC-based second passes and the complexity and QMC error-bound statements (3.2–3.3, Theorem 3.2 and Corollary 3.3 as stated, not the proofs), numerical results (4.1 analytic, manufactured and approximate-geometry tests; 4.2 asymptotic complexity on torus and sphereflake; 4.3 visualization), conclusion and reference list. Appendix proofs were not checked"
topics:
  - "radiance-cascades-gi"
  - "global-illumination"
  - "hierarchical-radiosity"
  - "fast-multipole"
  - "implicit-visibility"
  - "antiradiance"
  - "quasi-monte-carlo"
  - "low-rank-approximation"
seed_rank: 2850
seed_batch: "frontier-2026-12-10"
reviewed: "2026-12-10"
pool: "graphics"
relevance_score: 8
lineage: hierarchical-radiosity
cites:
  - title: "Modeling the Interaction of Light Between Diffuse Surfaces"
    url: "https://doi.org/10.1145/964965.808601"
    year: 1984
    arxiv: null
    doi: "10.1145/964965.808601"
  - title: "A Fast Algorithm for Particle Simulations"
    url: "https://doi.org/10.1016/0021-9991(87)90140-9"
    year: 1987
    arxiv: null
    doi: "10.1016/0021-9991(87)90140-9"
  - title: "Approximation of Boundary Element Matrices"
    url: null
    year: 2000
    arxiv: null
    doi: null
  - title: "Rendering Equation Revisited: How to Avoid Explicit Visibility Computations"
    url: null
    year: 1999
    arxiv: null
    doi: null
  - title: "A Study of the Fast Solution of the Occluded Radiosity Equation"
    url: null
    year: 2006
    arxiv: null
    doi: null
  - title: "Implicit Visibility and Antiradiance for Interactive Global Illumination"
    url: "https://doi.org/10.1145/1276377.1276453"
    year: 2007
    arxiv: null
    doi: "10.1145/1276377.1276453"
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
  - title: "Face Cluster Radiosity"
    url: "https://doi.org/10.1007/978-3-7091-6809-7_26"
    year: 1999
    arxiv: null
    doi: "10.1007/978-3-7091-6809-7_26"
  - title: "The Fast Multipole Method for Global Illumination"
    url: null
    year: 2004
    arxiv: null
    doi: null
  - title: "Instant Radiosity"
    url: "https://doi.org/10.1145/258734.258769"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258769"
  - title: "The Rendering Equation"
    url: "https://doi.org/10.1145/15886.15902"
    year: 1986
    arxiv: null
    doi: "10.1145/15886.15902"
  - title: "A Short Course on Fast Multipole Methods"
    url: "https://math.nyu.edu/faculty/greengar/shortcourse_fmm.pdf"
    year: 1997
    arxiv: null
    doi: null
see:
  - "1661-modeling-the-interaction-of-light-between-diffuse-surfaces"
  - "1166-a-fast-algorithm-for-particle-simulations"
  - "2818-implicit-visibility-and-antiradiance-for-interactive-global-illumination"
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
  - "1242-a-clustering-algorithm-for-radiosity-in-complex-environments"
  - "2846-face-cluster-radiosity"
  - "450-instant-radiosity"
  - "152-the-rendering-equation"
  - "1181-a-short-course-on-fast-multipole-methods"
---

# A N log^2 N Radiosity Method for Global Illumination with Provably Convergent Negative-Light Occlusion

## One-sentence takeaway

Split the radiosity operator into an occlusion-free transport and a separate "antiradiosity" (negative-light) term that has an explicit geometric shadow representation. The smooth occlusion-free part is compressed with a tailored FMM plus adaptive cross approximation (ACA) in O(N log N). Occlusion is then restored on the same low-rank interaction structure. A frustum-based variant gives an error-tunable O(N^{3/2} log^2 N) shadow-resolving solver. A quasi-Monte Carlo (QMC) variant gives an O(N log^2 N) solver with a deterministic, mesh-uniform point-wise error bound on the occlusion.

## Why it matters here

This is the "visibility-free far field plus a negative-light correction" design point. Card 2818 (antiradiance) framed it as the dense alternative to pruning M2L pairs by visibility in a Broadside M2L+RC (FMM multipole-to-local plus Radiance Cascades) GI prototype. Here it is carried out with actual multipole expansions and complexity and error bounds. Three things transfer to Anoptic's GI experiments. **The occlusion-free kernel is regular enough for a standard FMM** (a plug-in for any expansion of the 1/r^4 kernel, with surface normals folded in exactly). **Occlusion can reuse the low-rank interaction structure of that pass**, rather than refining links by visibility. **QMC over a fixed sample count per interaction gives provable shadow convergence** where hierarchical radiosity (1068, 1242, 2846) used heuristic ray counts. It is an offline CPU solver for diffuse surfaces only, so the transferable part is the operator split and the interaction structure, not a frame budget. The M2L+RC framing is this card's reading. The paper speaks of FMM octrees, ACA and antiradiosity, not radiance cascades.

## Key ideas

- **Reformulation.** Occlusion is isolated into a separate operator that depends explicitly on shadow geometry: valid blockers face the source, and the target lies in the blocker's shadow frustum. Antiradiosity is computed by explicit evaluation, where antiradiance (2818) iterated it with no convergence guarantee and took direct shadows from shadow maps. Uncompressed iterations coincide with classical radiosity, and direct light is included.
- **First pass: occlusion-free FMM + ACA, O(N log N).** Omitting occlusion makes the transport more regular and so more compressible. Back-face-culling interactions are handled with ACA. Compared with the earlier FMM-for-GI work, the exact treatment of normals reduces the embedded source dimension from 16 to 15 and the target dimension from 19 to 6. In tests, multipole order p = 3 keeps the multipole error at least an order of magnitude below the discretization floor, and ACA at tolerance 1e-9 takes only 0.3–1.2% of runtime.
- **Second pass, two ways.** (a) Frustum-based: extract a low-rank sparsity pattern, search the FMM octree top-down for matching shadow regions, and cluster targets, at O(N^{1/2}) per low-rank object. The total, O(N^{3/2} log^2 N), is close to the O(N^{3/2}) the authors cite as optimal for explicit shadow-boundary methods. (b) QMC-based: integrate negative-light transport per first-pass interaction with L samples, under a deterministic error bound independent of mesh refinement, given reasonable mesh and geometry regularity. This variant is N^{1/2} faster, O(N log^2 N).
- **Evidence.** The tests use an analytic scene with a closed-form solution, a manufactured multi-bounce solution, and concentric spheres for approximated geometry. Both methods converge to the piecewise-constant projection floor, with tunable occlusion floors. In the accuracy-versus-runtime comparison, every frustum-based run is matched by a QMC-based run that is faster and at least as accurate. Work counts scale as predicted on a tilted torus (544 to 2,093,800 triangles) and a level-3 sphereflake (1,056 to 2,347,752 triangles). The visualization is a sphereflake with over 6.3 million triangles.
- **Implementation.** Python with Numba-compiled kernels and AdaptOctree for the adaptive octree, on one node with two 48-core Xeon Sapphire Rapids CPUs and 1 TB of RAM.

## Caveats

The method handles diffuse surfaces only, with piecewise-constant radiosity per triangle. The error guarantees need mesh and geometry regularity: fractal geometry must be capped, as with the level-3 sphereflake. The ACA step is heuristic; the authors list a proven ACA guarantee and an L2 bound from the point-wise QMC bound as open. There is no GPU implementation; GPUs and non-diffuse surfaces are named as future work. Timings come from one large CPU node in a Python/Numba code, so absolute runtimes say little about real-time use. No code release is mentioned in the paper. This card read the theorems as stated and did not verify the appendix proofs.

## Links

- arXiv: https://arxiv.org/abs/2612.14693
- PDF: https://arxiv.org/pdf/2612.14693
