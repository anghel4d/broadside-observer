---
title: "A proof of the polygonal Faber–Krahn inequality"
authors:
  - "Yutian Li"
year: 2026
venue: "arXiv preprint (math.SP)"
arxiv: "2611.27968"
doi: null
source: "https://arxiv.org/abs/2611.27968"
version_reviewed: "v1"
topics:
  - "spectral-geometry"
  - "shape-optimization"
  - "isoperimetric-inequalities"
  - "regular-polygons"
  - "polya-szego"
seed_rank: 2744
seed_batch: "curiosity-2026-11-29"
reviewed: "2026-11-28"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "A proof of the polygonal Faber–Krahn inequality"
    url: "https://arxiv.org/abs/2611.27968"
    year: 2026
    arxiv: "2611.27968"
    doi: null
  - title: "The Pólya–Szegő inequalities for polygons"
    url: "https://arxiv.org/abs/2611.22305"
    year: 2026
    arxiv: "2611.22305"
    doi: null
  - title: "On the polygonal Faber–Krahn inequality"
    url: "https://doi.org/10.5802/jep.250"
    year: 2024
    arxiv: null
    doi: "10.5802/jep.250"
  - title: "Proof of the polygonal Saint–Venant inequality conjectured by Pólya–Szegő"
    url: "https://arxiv.org/abs/2611.24573"
    year: 2026
    arxiv: "2611.24573"
    doi: null
see:
  - "2665-proof-of-the-polygonal-saint-venant-inequality-conjectured-by-polya-szego"
---

# A proof of the polygonal Faber–Krahn inequality

## One-sentence takeaway

Pólya and Szegő's 1951 conjecture is proved. Among simple polygons of given area with at most n sides, the regular n-gon uniquely minimizes the first Dirichlet eigenvalue, so it has the lowest fundamental tone. The paper also gives the optimal linear penalty for using fewer sides, and the proof fits in a few pages: cut the polygon into convex cells, then compare each cell with an isosceles triangle.

## Why it's lovely

"Which drum shape sounds lowest?" has been answered for the disk since Faber and Krahn in the 1920s. For polygons, Steiner symmetrization only settles the triangle and the square, because symmetrizing a pentagon can add sides. The new argument stays elementary in shape. The regular n-gon is n congruent isosceles triangles whose ground state has zero normal derivative on the spokes, so its eigenvalue is n·F(2π/n), where F is the mixed Dirichlet–Neumann eigenvalue of an isosceles triangle. Any other polygon is partitioned into convex cells with bases on its boundary. A Fourier comparison shows each cell beats the triangle with the same "missing angle". A supporting-tangent property of F then sums the cells into the bound. This completes a fast-moving November: the library already carded the torsional-rigidity (Saint-Venant) twin as 2665, and the same partition idea comes from that line of work. As a bonus, the inequality gives sharp hexagonal bounds for periodic convex tilings, a honeycomb-flavoured statement that will appeal to anyone who builds hex grids.

## Key ideas

- **Theorem 1.1.** For a simple polygon P with k sides, Φ(P) = |P|λ₁(P) ≥ c_k, with equality exactly for the regular k-gon. For 3 ≤ k ≤ n, Φ(P) ≥ c_n + (n−k)Δ_n with Δ_n = c_{n−1} − c_n > 0, and the coefficient Δ_n is optimal.
- **Triangle reduction.** c_n = nF(2π/n), with F(α) = |I_α|λ₁^{DN}(I_α) for the isosceles triangle with apex angle α, Dirichlet on the base and Neumann elsewhere.
- **Three ingredients.** (i) A convex cell with base angles summing to π−γ has mixed eigenvalue ≥ F(γ), proved by comparing Fourier transforms of conformal area densities. (ii) For n ≥ 4 the tangent to F at 2π/n supports its graph on [0, π). (iii) Any simple polygon splits into convex cells with bases on ∂P, following the Bogosel–Bucur–Fragalà partitions. Restricting a Dirichlet test function to the cells and summing gives the bound.
- **Extras.** Strict log-convexity of an interpolation of regular-polygon eigenvalues for parameters ≥ 4 (recovering the Dahne–Gómez-Serrano–Pech-Alberich monotonicity of c_j/c_{j+1}), upper bounds for inverse spectral moments, and sharp hexagonal bounds for periodic convex polygonal tilings and for partitions of a convex polygon.

## Caveats

Priority is shared. The paper itself cites Hedong Wang's "The Pólya–Szegő inequalities for polygons" (arXiv 2611.22305, posted 17 Nov), which proves the eigenvalue and torsion inequalities for every n ≥ 5 together with quadratic stability. Li's paper (20 Nov) is an independent route with additional consequences, not the first proof. Both are unrefereed v1 preprints. Li states that OpenAI's ChatGPT helped develop parts of the Fourier comparison and the partition argument, check estimates and equality cases, and revise the text. I read the introduction, the proof of the main theorem and the AI statement, not the full Fourier-comparison section.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.27968
- PDF: https://arxiv.org/pdf/2611.27968
- Wang, The Pólya–Szegő inequalities for polygons: https://arxiv.org/abs/2611.22305
- Bogosel–Bucur, On the polygonal Faber–Krahn inequality (2024): https://doi.org/10.5802/jep.250
