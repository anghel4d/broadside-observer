---
title: "Eigenvalues of doubly stochastic matrices in large orders"
authors:
  - "Brecht Verbeken"
  - "Vincent Ginis"
year: 2026
venue: "arXiv preprint (math.SP)"
arxiv: "2611.30905"
doi: null
source: "https://arxiv.org/abs/2611.30905"
version_reviewed: "v2 (24 Nov 2026)"
topics:
  - "doubly-stochastic-matrices"
  - "eigenvalue-regions"
  - "convex-geometry"
  - "computer-assisted-proof"
  - "linear-algebra"
seed_rank: 2745
seed_batch: "curiosity-2026-11-29"
reviewed: "2026-11-28"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "Eigenvalues of doubly stochastic matrices in large orders"
    url: "https://arxiv.org/abs/2611.30905"
    year: 2026
    arxiv: "2611.30905"
    doi: null
see: []
---

# Eigenvalues of doubly stochastic matrices in large orders

## One-sentence takeaway

The Perfect–Mirsky question asks whether the eigenvalues of N×N doubly stochastic matrices fill exactly the union of the regular k-gons (k ≤ N) inscribed in the unit circle. This paper proves the answer is yes for every N ≥ 450, by hand for N ≥ 10^30 and with computer-checked certificates down to 450. It also settles orders 5 (strictly larger region) and 6 (yes).

## Why it's lovely

The proof starts from a picture you can hold in your head. Put one unit of mass at each coordinate of a unit eigenvector. If Av = zv, row i draws mass A_ij from mark v_j, so its centre of mass is z·v_i. The column sums say every mark gives away exactly one unit in total. From this bookkeeping the sum of the row variances comes out to exactly 1 − |z|². The regular N-gon contains the disk of radius cos(π/N). So an eigenvalue outside the polygons would force that variance sum below sin²(π/N), meaning almost no spread, and the rest of the argument shows the marks cannot then rotate far enough. Doubly-stochastic is "mass in = mass out", the same invariant behind mixing, transport and splatting kernels, which is why the picture feels familiar even though the paper has no graphics application. The section titles ("What the polygon remembers") make it read more like an essay than a lemma pile.

## Key ideas

- **Setup.** D_N is the set of eigenvalues of N×N doubly stochastic matrices, and U_N = ∪_{j≤N} Π_j with Π_j the convex hull of the j-th roots of unity. U_N ⊆ D_N comes from convex combinations of powers of a cycle (Kingman, Perfect–Mirsky). The question is whether D_N = U_N.
- **Marked configurations.** For row-stochastic matrices, z is an eigenvalue iff zK ⊆ K for the hull K of the eigenvector (the Karpelevič picture). Column sums add a mass constraint: each mark supplies exactly one unit (Proposition 1).
- **Variance identity.** The sum of the row variances is 1 − |z|². Comparing permutations of the outer marks and following a random mark through a quarter turn gives Theorem 5, D_N = U_N for N ≥ 10^30, by pencil and paper.
- **Down to 450.** Counting marks between concentric circles plus a finite set of computer-verified inequalities gives Theorem 6, D_N = U_N for N ≥ 450.
- **Small orders.** Computer-assisted proofs show that at order 5 the region is U_5 plus segments from the origin to two conjugate arcs traced by roots of quartics. At order 6 the square, pentagon and hexagon already give everything.

## Caveats

This is an unrefereed preprint (v2). Orders 7–449 are not settled here. Earlier computations by Harlev, Johnson and Lim led them to conjecture D_N = U_N for 6 ≤ N ≤ 11. The 450 threshold and the order-5/6 results rest on machine-generated certificates. The authors say GPT 6.2 Ultra (ChatGPT 6.2 Astra with ultra reasoning) wrote the verification software and generated the certificates fully autonomously, and that the authors checked them. ChatGPT Pro 6 discussions helped find inequalities used in the hand proof, and Codex helped with the exposition. I read the introduction, Section 1, the statements of Theorems 2, 5 and 6, and the AI statement. I did not check the appendices.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.30905
- PDF: https://arxiv.org/pdf/2611.30905
