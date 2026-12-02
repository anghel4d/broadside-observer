---
title: "The limit shape of uniform alternating sign matrices"
authors:
  - "Alexey Bufetov"
  - "Evgeny Obukhov"
year: 2026
venue: "arXiv preprint (math.PR, math-ph); announced in arXiv:2609.16994"
arxiv: "2612.02173"
doi: null
source: "https://arxiv.org/abs/2612.02173"
version_reviewed: "v1"
topics:
  - "alternating-sign-matrices"
  - "six-vertex-model"
  - "limit-shapes"
  - "arctic-curve"
  - "bethe-ansatz"
  - "painleve-vi"
  - "lean4"
seed_rank: 2786
seed_batch: "curiosity-2026-12-03"
reviewed: "2026-12-02"
pool: "maths-foundations"
relevance_score: 8
cites:
  - title: "The limit shape of uniform alternating sign matrices"
    url: "https://arxiv.org/abs/2612.02173"
    year: 2026
    arxiv: "2612.02173"
    doi: null
  - title: "Lean formalization of the limit shape of uniformly random alternating sign matrices (GitHub)"
    url: "https://github.com/evgobmm/asm-limit-shape"
    year: 2026
    arxiv: null
    doi: null
see:
  - "1121-random-domino-tilings-and-the-arctic-circle-theorem"
  - "2080-gaussian-free-field-limits-throughout-the-balanced-six-vertex-regime"
---

# The limit shape of uniform alternating sign matrices

## One-sentence takeaway

A uniformly random N×N alternating sign matrix, equivalently square ice (the six-vertex model at Δ = 1/2 with domain-wall boundary), has a deterministic macroscopic height function c(x, y). Large deviations from it have probability exp(−aN²). The paper writes c down explicitly in two equivalent ways, via a Fredholm-determinant variational problem or via a Painlevé VI solution plus a linear elliptic PDE, and machine-checks the theorem in Lean.

## Why it's lovely

ASMs are the matrices behind the Mills–Robbins–Rumsey conjecture and Zeilberger's 1996 enumeration (1, 2, 7, 42, 429, …). Draw a big random one and you see the familiar picture: frozen corners, a disordered "liquid" middle, and an arctic curve between them. For domino tilings of the Aztec diamond (card 1121) that picture has been rigorous since the 1990s, because dimers are free-fermionic and determinantal tools apply. Square ice is the interacting cousin (Δ = 1/2, not 0). Colomo–Pronko and Colomo–Sportiello predicted its arctic curve, and Aggarwal proved it, but the actual surface inside the liquid region stayed out of reach. This paper gets it by combining the Lammers–Tassy variational principle with a rigorous Bethe-ansatz analysis of the periodic six-vertex model in external fields. Painlevé VI turns up in the formula, and the construction fits Kenyon–Prause's conductivity-harmonic framework. I find this kind of picture irresistible: a random combinatorial object whose shape is ruled by an integrable ODE. For Anoptic it's a reminder that "random tiling" textures and procedural ice patterns have exact macroscopic profiles worth sampling against. That bridge is mine.

## Key ideas

- **Theorem 1.1.** The scaled corner-sum height c_N converges uniformly to c on [0,1]², with P(sup|c_N − c| > ε) ≤ exp(−a_ε N²).
- **Frozen part and symmetries.** c = 0 in the lower-left frozen corner where Q(x, y) = x² + y² − xy − x − y + 1/4 ≥ 0 (the arctic curve). c(x, 1/2) = x/2 on the midlines, and the reflection symmetries c(1−x, y) = y − c(x, y), c(x, 1−y) = x − c(x, y) hold.
- **Liquid part, version 1.** c is the stationary value of Φ_{x,y}(B, θ), built from a Fredholm-determinant quotient P(B, v) for an explicit kernel on [−B, B]. The stationary point exists and is unique (Theorem 5.6).
- **Liquid part, version 2.** A Painlevé-VI-type ODE for r(B) gives ρ(B) = r/ sinh 3B, which drives a linear elliptic system ∂²_B F + ∂²_θ F = 2ρ ∂_B F with explicit Cauchy data. Proposition 4.5 proves the two descriptions agree.
- **Formal proof.** An unconditional Lean formalization of Theorem 1.1 is public. It follows the paper's plan, but not line by line.

## Caveats

This is a v1 preprint. The authors' AI statement is one line: "ChatGPT was used at all stages of this project." The law of large numbers is proved, but local statistics and fluctuations (for example a GFF limit, see card 2080 for the balanced regime) are not. I read the abstract, the statement and history sections, the proof plan and the AI and Lean statements, not the Bethe-ansatz condensation estimates.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.02173
- PDF: https://arxiv.org/pdf/2612.02173
- Lean formalization: https://github.com/evgobmm/asm-limit-shape
