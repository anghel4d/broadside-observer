---
title: "Weft: A Composable Programming Model and Compiler for High-Performance CPU Kernels"
authors:
  - "Zhenyu Zhang"
  - "Yanhu Wang"
  - "Shuhao Ren"
  - "Fan'an Meng"
  - "Hongjun Dai"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.40002"
doi: null
source: "https://arxiv.org/abs/2612.40002"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, discussion (author decisions, portability, correctness, adoption), conclusion"
topics:
  - "cpu-kernels"
  - "simd"
  - "compilers"
  - "domain-specific-languages"
  - "quantized-inference"
seed_rank: 2972
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "languages"
relevance_score: 8
---

# Weft: A Composable Programming Model and Compiler for High-Performance CPU Kernels

## One-sentence takeaway

Weft, an extension of Triton, lets a CPU kernel author state how the kernel organizes its work (what stored bits mean, how arithmetic forms intermediates, which computations share prepared data, how long state lives) separately from where values physically reside, and its compiler picks storage, layouts and vector or matrix instructions for x86 and RISC-V.

## Why it matters here

Engine and inference kernels on CPUs are usually rewritten per instruction set and per data format. Weft's split between logical organization and physical realization is the same idea as a portable kernel layer for Anoptic's CPU-side work: write the meaning once, let a backend choose the realization, and check each candidate against a numerical contract.

## Key ideas

- A scope fixes what each computation observes, never where a value resides; each organizational decision is stated at its own logical scope.
- The compiler uses those definitions to choose storage, layouts and vector or matrix instructions on x86 and RISC-V.
- A partition-preservation theorem states that splitting logical values and state across physical storage preserves the permitted numerical results and observable effects.
- Across 543 matched operator-platform comparisons on four CPUs, generated kernels reach per-target geometric-mean speedups of 1.32-1.83x over production libraries; in 8 llama.cpp deployments, prompt processing and token generation speed up by geometric means of 1.27x and 1.14x.
- Adding a second weight format to a complete kernel takes 70 source tokens, 75-86% fewer than in four other approaches.
- The conclusion suggests agents could search arithmetic forms, preparation scopes and state lifetimes, since each candidate has defined numerical semantics that can be checked against a contract before measurement ranks it.

## Caveats

- Current backends target x86 and RISC-V; an Arm backend is listed as planned, and a GPU backend is only a direction.
- The speedups are geometric means over the paper's own comparison set of operators and deployments.
- The correctness argument covers partitioning; each primitive carries a separate obligation to realize its declared operation.

## Links

- Abstract: https://arxiv.org/abs/2612.40002
- HTML: https://arxiv.org/html/2612.40002
- PDF: https://arxiv.org/pdf/2612.40002
