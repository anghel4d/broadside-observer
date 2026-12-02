---
title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices"
authors:
  - "Anthropic"
year: 2026
venue: "anthropics/formal-math (GitHub), lattices paper 1 of 4, November 2026; unreviewed, Lean 4 formalization alongside"
arxiv: null
doi: null
source: "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
version_reviewed: "web PDF dated November 2026 (fetched 2026-12-02)"
topics:
  - "lattice-isomorphism"
  - "discrete-gaussian-sampling"
  - "module-lwe"
  - "post-quantum-cryptanalysis"
  - "quantum-algorithms"
  - "lean4"
  - "ai-generated-math"
seed_rank: 2783
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 9
lineage: ai-mathematical-reasoning
cites:
  - title: "Galactic quasi-polynomial quantum algorithms for integral and module lattices (paper 1)"
    url: "https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf"
    year: 2026
    arxiv: null
    doi: null
  - title: "Four papers on lattices: a Lean 4 formalization (README)"
    url: "https://github.com/anthropics/formal-math/tree/main/lattices"
    year: 2026
    arxiv: null
    doi: null
  - title: "Initial Assessment of Anthropic's Findings on Lattice Cryptography (CIRG statement 1)"
    url: "https://cirg.org/statements/1/"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2729-strongly-polynomial-linear-programming"
---

# Galactic quasi-polynomial quantum algorithms for integral and module lattices

## One-sentence takeaway

An internal Claude research model found quantum algorithms that run in quasi-polynomial time for several lattice problems. They sample discrete Gaussians on the dual of any integral lattice down to width O(√m), recognise any rotated copy of Z^m, and solve approximate SVP/SIVP/CVP and random search Module-LWE over power-of-two cyclotomic rings when the module rank is polylogarithmic. The results come with a Lean 4 formalization, and the paper itself calls them "galactic": asymptotic only, nowhere near ML-KEM or ML-DSA parameters.

## Why it's lovely

The headline is cryptanalysis, but the prettiest piece is an old puzzle. Someone hands you the Gram matrix of a basis and promises the lattice is just the integer grid Z^m, rotated. Can you find the axes? The best classical algorithms the paper cites are still exponential, about 2^{0.2m}. Theorem 1.1 does it in quasi-polynomial quantum time. "Class states" are built from Gaussian samples on duals of rescaled copies of the lattice. A hidden-subgroup step finds the isometries that act trivially mod 2, and an orthonormal basis is lifted from modulus 2^j to 2^{j+1}, as in Szydlo's classical scheme but with copies of quantum states in place of an isometry oracle. Part 2 replaces the usual number-field toolkit with "slopes" and a canonical filtration of module lattices. That's my gloss: it's the Harder–Narasimhan / Stuhler–Grayson idea from geometry. Part 3 computes the filtration and bounds the maximal slopes of Weyl modules. A deep geometric idea becomes an algorithm. The process matters for Broadside too. The papers were machine-discovered and machine-formalized (132 main statements checked by Comparator, plus kernel replay in Lean and nanoda), then handed to a human review group (CIRG) under responsible disclosure before release. It's the provenance-first pattern we want for agent outputs, at research scale. The bridge to Broadside is mine, not the paper's.

## Key ideas

- **Rotations of Z^m (Theorem 1.1).** A Las Vegas quantum algorithm takes the Gram matrix of a lattice isometric to Z^m and returns U ∈ GL_m(Z) with UᵀGU = I. Its steps and qubits are bounded by T(m, β) = m^{4 log m + 4 log log 4m} β^{C_T}. This solves search lattice isomorphism for Z^m, and Part 5 extends it to Barnes–Wall lattices and to orthogonal decomposition into indecomposable summands.
- **Gaussian sampler (Corollary 1.5).** It samples discrete Gaussians of width ≥ C√m on the dual of *any* integral lattice of rank m, and decodes up to distance 1/2. This sampler is the engine for everything else.
- **Module lattices (Theorems A–D).** For rank k ≤ log^{O(1)} n over Z[x]/(xⁿ+1), the algorithms compute the canonical filtration and approximate SVP, SIVP and CVP within O(kn). They solve random search Module-LWE (d ≤ polylog n samples, short secret and error, prime q with Cdσ²n ≤ q ≤ 2ⁿ) and find the densest rank-one submodule, which for NTRU with a key of norm below √q contains the key.
- **Formalization.** The repo states 132 main and 190 further statements in Lean over a ~1,000-line quantum word-RAM model. They are checked by Comparator from the three standard axioms, with a stated trust base (definitions, Challenge files, checkers). AI readers, not humans, compared the statements with the text.
- **Scale (CIRG).** For rank k over degree-n rings the cost is n^{poly(k) log n}. ML-KEM and ML-DSA raise security by increasing k with n = 256 fixed, which is the direction the attack does not exploit. CIRG estimates even 2^1000 quantum operations would be far below its cost for ML-KEM-512 and ML-DSA-44.

## Caveats

These are unrefereed, AI-discovered results. The Lean check covers the formal statements, and whether those match the printed theorems is for readers to judge (`docs/departures.md` lists the differences). The attack is galactic for deployed parameters, and CIRG still recommends continuing the PQC transition at the highest security level each application can support. I read the abstract, the overview, Theorem 1.1 with its definitions, the Part 1 limitations and related work, the repo README and the CIRG statement. I did not read Parts 2–5 or papers 2–4 (the SVP⇄SIS/LWE reductions, the converse of the dual attack, and classical PKE from GapSVP). This card was handed over by Curiosity 2026-12-01, which flagged the paper when only its title was public.

## Links

- Paper 1 PDF (GitHub): https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf
- Repository README (four papers + Lean formalization): https://github.com/anthropics/formal-math/tree/main/lattices
- CIRG initial assessment (30 Nov 2026): https://cirg.org/statements/1/
