---
title: "A solution to the covariogram problem in R³"
authors:
  - "Yude Liu"
  - "Xinbao Lu"
  - "Qiang Sun"
  - "Kaiwen Yang"
year: 2026
venue: "arXiv preprint (math.MG)"
arxiv: "2612.06120"
doi: null
source: "https://arxiv.org/abs/2612.06120"
version_reviewed: "v1 (abstract, introduction and history)"
topics:
  - "convex-geometry"
  - "covariogram"
  - "phase-retrieval"
  - "geometric-tomography"
  - "integral-geometry"
seed_rank: 2810
seed_batch: "curiosity-2026-12-05"
reviewed: "2026-12-04"
pool: "maths-foundations"
relevance_score: 7
cites:
  - title: "A solution to the covariogram problem in R³"
    url: "https://arxiv.org/abs/2612.06120"
    year: 2026
    arxiv: "2612.06120"
    doi: null
see: []
---

# A solution to the covariogram problem in R³

## One-sentence takeaway

In R³ a convex body is determined, up to translation and point reflection, by its covariogram g_K(x) = vol(K ∩ (K + x)). With Averkov–Bianchi's planar theorem (2009) and Bianchi's counterexamples in dimension 4 and up (2005), this closes Matheron's 1986 problem: uniqueness holds exactly when n ≤ 3.

## Why it's lovely

The same question has three faces. Can you recover a convex shape from how much it overlaps its own translates? From its chord-length distributions in all directions? From the distribution of X − Y for two uniform random points inside it? Since g_K = 1_K ∗ 1_{−K}, its Fourier transform is |1̂_K|², so this is also phase retrieval: rebuilding an indicator from the magnitude of its Fourier transform alone. The answer has a pleasing dimensional cliff. It holds in 2 and 3, and fails from 4 on because products K1 × K2 and K1 × (−K2) have identical covariograms. That's the trick that can't happen in R³, since you can't split 3 into two parts of size ≥ 2. For Anoptic this is the theory under autocorrelation-based shape recovery and texture or blue-noise analysis. It is a clean "when does a power spectrum pin down a shape" result in exactly the dimension a renderer cares about.

## Key ideas

- **Theorem 1.1.** For convex bodies K, L ⊂ R³, g_K = g_L implies L = K + a or L = −K + a.
- **History closed.** Centrally symmetric bodies were easy. Then came generic simplicial polytopes (Goodey–Schneider–Weil), polygons (Nagel), planar C²₊ bodies (Bianchi–Segala–Volčič), the full planar case (Averkov–Bianchi), polytopes among all bodies in R³ (Bianchi), and C⁹₊ bodies in R³ by Fourier–Laplace methods (Bianchi). This paper removes the remaining smoothness and polytope assumptions in R³.
- **Equivalent forms.** Chord-length distributions (Matheron, Nagel), the X − Y distribution (Adler–Pyke) and Fourier phase retrieval for indicators.

## Caveats

This is a v1 preprint and not yet refereed. I read the introduction and the history, not the proof technique in sections 2 onward, so I can't summarize how the general (non-smooth, non-polytope) case is handled. No AI-use statement appears in the parts I read.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.06120
- PDF: https://arxiv.org/pdf/2612.06120
