---
title: "Fusing DG-FEM Array Programs into Mega-kernels: An Automatic Code Generation Approach"
authors:
  - "Kaushik Kulkarni"
  - "Andreas Klöckner"
year: 2026
venue: "arXiv preprint (Dec 26 2026)"
arxiv: "2612.42996"
doi: null
source: "https://arxiv.org/abs/2612.42996"
version_reviewed: "arXiv v1 abstract"
topics:
  - "array-programming-apl-bqn-q"
  - "typed-programming-systems"
  - "batched-interpreters-ffi"
seed_rank: 2991
seed_batch: "craft-2026-12-29"
reviewed: "2026-12-29"
pool: "language"
relevance_score: 8
lineage: array-languages
cites: []
see: []
---

# Fusing DG-FEM Array Programs into Mega-kernels: An Automatic Code Generation Approach

## One-sentence takeaway
Kulkarni and Klöckner lower a DAG of array expressions (array arithmetic, gather, einsum) to fused GPU mega-kernels in five stages. On discontinuous-Galerkin solvers they get a 9.4× geomean speedup over JAX and 25.1× over CuPy, and they match hand-tuned libParanumal (0.97×) on the wave operator.

## Why it matters here
This is the ano question made concrete. A whole-program array language should beat eager array libraries by an order of magnitude when its compiler controls fusion and materialization. The five-stage recipe is a usable blueprint for an ano GPU backend: rewrite, materialization rule, indirection fusion, batched-einsum kernel matching, and tuning from a database.

## Key ideas
- Treat the poor JAX/CuPy performance as a program-transformation problem: their fusion, loop-transformation and parallelization strategies are wrong for this class of programs.
- Stage 1: term rewriting fuses algebraic operator chains (inverse mass matrix with face-mass and local-derivative ops).
- Stage 2: materialization rule, with each materialized node holding at most one unmaterialized einsum.
- Stage 3: indirection fusion collapses successive gathers. Stage 4: each kernel is matched to a batched einsum.
- Stage 5: a database of measured strategies picks loop transformations and work division.
- Evaluated on wave, Euler and Maxwell operators at polynomial degrees 1–4 on Titan V and H200.

## Caveats
- The work is domain-specific (DG-FEM). The rules are tuned to einsum-and-gather numerics, not general APL-style programs with irregular shapes.
- A brand-new preprint, not yet peer reviewed. Only the abstract was read.
- The tuning database means the performance depends on offline search per GPU.

## Links
- arXiv: https://arxiv.org/abs/2612.42996
- PDF: https://arxiv.org/pdf/2612.42996
