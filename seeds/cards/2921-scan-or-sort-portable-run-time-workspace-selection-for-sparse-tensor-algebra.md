---
title: "Scan or Sort? Portable Run-Time Workspace Selection for Sparse Tensor Algebra"
authors:
  - "Linus Sheaff"
  - "Shideh Hashemian"
  - "Michael F. P. O'Boyle"
  - "Jackson Woodruff"
year: 2026
venue: "arXiv:2612.28980 [cs.PF], December 2026"
arxiv: "2612.28980"
doi: null
source: "https://arxiv.org/abs/2612.28980"
version_reviewed: "arXiv:2612.28980v1 (17 Dec 2026), full PDF read"
topics:
  - "sparse-tensor-algebra"
  - "workspace-selection"
  - "runtime-guards"
  - "microbenchmarking"
  - "array-languages"
  - "compilers"
seed_rank: 2921
seed_batch: "craft-2026-12-19"
reviewed: "2026-12-19"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "Finch: Sparse and Structured Tensor Programming with Control Flow"
    url: "https://dl.acm.org/doi/10.1145/3720473"
    year: 2025
    arxiv: null
    doi: "10.1145/3720473"
  - title: "Autoscheduling for sparse tensor algebra with an asymptotic cost model"
    url: "https://dl.acm.org/doi/10.1145/3519939.3523442"
    year: 2022
    arxiv: null
    doi: "10.1145/3519939.3523442"
see:
  - "2300-parallel-sparse-outputs-for-tensor-compilers"
  - "2328-how-the-dirty-set-moves-schedule-reuse-in-incremental-sparse-matrix-multiplication"
---

# Scan or Sort? Portable Run-Time Workspace Selection for Sparse Tensor Algebra

## One-sentence takeaway

COAST compiles sparse tensor operations into multiple candidate workspace kernels (dense-scan, sparse-sort, or no-workspace merge) and selects among them at runtime via three-tier guards parameterized by install-time hardware microbenchmarks—achieving a 2.03× geometric-mean speedup over TACO, 2.2× over Intel MKL, and 92% of an optimal oracle across real-world sparse workloads.

## Why it matters here

Whenever `ano` compiles sparse array operations or Anoptic/GRID COMMAND scatters unordered updates into sorted compressed buffers (spatial grids, adjacency lists, sparse delta tables), you hit the exact same fork: a dense scratch array gives O(1) scatter and O(columns) scan-out, while a sparse touched-list gives O(nnz) space and O(nnz log nnz) sort-out, and the wrong choice costs an order of magnitude. COAST's design is a clean, portable template for runtime kernel dispatch: calibrate a small table of hardware primitive timings once at install time (scan cost, sort/inversion cost, L2 vs. DRAM flop cost), then emit tiered guards that exit as soon as cheap metadata or one-pass bounds settle the winner—avoiding both static guesswork and per-input profiling.

## Key ideas

- **Three output-building strategies.** Dense workspace (one cell per output column, O(1) scatter, full scan to emit nonzeros), sparse workspace (append touched columns, sort touched indices before emitting), and direct merge (no workspace when inputs are already ordered, e.g., element-wise products or short sums).
- **Install-time primitive microbenchmarking.** Rather than hardcoding thresholds, COAST measures basic hardware primitive costs once per machine (e.g., dense scan cell cost `c_scan`, sort inversion cost `c_inv`, L2/DRAM flop costs, emit costs). Between their two test CPUs (i7-8700K vs. Core 5 210H), `c_scan` changed by 2.7× and the critical `c_scan / c_inv` ratio shifted by 27%, automatically moving the crossover point toward dense workspaces on the second machine.
- **Three-tier runtime guards.** Each guard escalates only when the previous tier cannot decide:
  - *Tier 0 (O(1), ~70 ns):* metadata-only rules (e.g., <1,024 total input nonzeros → sparse workspace; short sum chains → merge). Settles 6.8% of benchmarks.
  - *Tier 1 (one pass):* computes exact work and upper/lower bounds on output nonzeros and disorder; exits immediately if the entire interval favors one strategy. Settles 23.2% of benchmarks.
  - *Tier 2 (sampled symbolic pass):* runs symbolic execution on rows sampled proportionally to work (pricing all `2^(m-1)` workspace combinations for fused chains of length `m`). Settles the remaining 70%.
- **Low guard overhead that shrinks with scale.** Across SuiteSparse, HPEC sparse DNN, and SNAP kernels, guards add 2.5% geometric-mean runtime overhead (included in all reported times), and because guard cost scales linearly while SpGEMM/chain work scales super-linearly, guard share shrinks on larger inputs.
- **Cross-machine portability.** On the primary CPU (i7-8700K), COAST hits 91% exact decision accuracy (97% within 5% of fastest), 2.03× geomean over TACO, 2.2× over MKL (MKL = 0.92× TACO), ~1.86× over GraphBLAS (1.09× TACO), and 92% of oracle. On the secondary CPU (Core 5 210H), re-running only the microbenchmarks preserves 93% exact accuracy (94% within 5% of fastest).

## Caveats

All benchmarks are pinned to a single CPU performance core (GCC 13.3.0 `-O3`, turbo boost off, median of 5 runs); multi-threaded parallel SpGEMM and GPU scatter workspaces are not evaluated. Only two x86 Intel CPUs are tested—no ARM or AMD microarchitectures. Fused chains have no Tier 1 bounds because intermediate row structures are unknown, so chains >1,024 nonzeros always pay Tier 2 sampling. The authors disclose using Claude to help build and install competing strategies, clean up the codebase, and build testing infrastructure.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.28980
- PDF: https://arxiv.org/pdf/2612.28980.pdf
