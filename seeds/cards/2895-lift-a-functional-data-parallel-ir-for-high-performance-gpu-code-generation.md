---
title: "LIFT: A Functional Data-Parallel IR for High-Performance GPU Code Generation"
authors:
  - "Michel Steuwer"
  - "Toomas Remmelg"
  - "Christophe Dubach"
year: 2017
venue: "Proceedings of the 2017 IEEE/ACM International Symposium on Code Generation and Optimization (CGO '17), pp. 74–85"
arxiv: null
doi: "10.1109/CGO.2017.7863730"
source: "https://eprints.gla.ac.uk/146596/"
version_reviewed: "Accepted version from Glasgow Enlighten (12 pages plus artifact appendix), read in full except the artifact-evaluation appendix: introduction, related work (Figure 1 landscape), the Lift IL (algorithmic, parallel, address-space, data-layout and vectorisation patterns), the IR and its type system, the compilation stages (type and length inference, memory allocation, view-based multi-dimensional array accesses with arithmetic simplification, barrier elimination, control-flow simplification, OpenCL generation), experimental setup, the 12-benchmark evaluation and conclusion"
topics:
  - "array-languages"
  - "data-parallel-ir"
  - "gpu-code-generation"
  - "parallel-patterns"
  - "opencl"
  - "rewrite-rules"
  - "dependent-types"
  - "fusion"
seed_rank: 2895
seed_batch: "archive-2026-12-16"
reviewed: "2026-12-16"
pool: "languages"
relevance_score: 8
lineage: array-languages
cites:
  - title: "Generating performance portable code using rewrite rules: from high-level functional expressions to high-performance OpenCL code"
    url: "https://doi.org/10.1145/2784731.2784754"
    year: 2015
    arxiv: null
    doi: "10.1145/2784731.2784754"
  - title: "Accelerating Haskell array codes with multicore GPUs"
    url: "https://doi.org/10.1145/1926354.1926358"
    year: 2011
    arxiv: null
    doi: "10.1145/1926354.1926358"
  - title: "Optimising purely functional GPU programs"
    url: "https://doi.org/10.1145/2500365.2500595"
    year: 2013
    arxiv: null
    doi: "10.1145/2500365.2500595"
  - title: "Halide: A language and compiler for optimizing parallelism, locality, and recomputation in image processing pipelines"
    url: "https://doi.org/10.1145/2491956.2462176"
    year: 2013
    arxiv: null
    doi: "10.1145/2491956.2462176"
  - title: "Delite: A compiler architecture for performance-oriented embedded domain-specific languages"
    url: "https://doi.org/10.1145/2584665"
    year: 2014
    arxiv: null
    doi: "10.1145/2584665"
---

# LIFT: A Functional Data-Parallel IR for High-Performance GPU Code Generation

## One-sentence takeaway

A lambda-calculus IR whose primitives are OpenCL-shaped parallel patterns (mapGlb/mapWrg/mapLcl/mapSeq, reduceSeq, iterate, toLocal/toGlobal, split/join/zip/gather/scatter/slide, vectorise) can be compiled to GPU kernels within about 5% of hand-tuned OpenCL on average, provided the compiler exploits the patterns' semantics: infer array lengths in a dependent type system, allocate memory only for patterns that compute, turn every data-layout pattern into a "view" that becomes a simplified index expression rather than a copy, and drop barriers wherever no split/join/gather/scatter separates two local maps.

## Why it matters here

This is the closest published blueprint for the back half of an ano compiler: keep the program as composed array combinators all the way down to the target, and make layout operations (reshape, transpose, zip, windows) free by compiling them into index arithmetic instead of materialising them. The view mechanism is effectively fusion for data-movement operators, and the paper's ablation shows it is the optimisation that matters: without array-access simplification, matrix multiply and convolution run 10–20× slower and kernels balloon to megabytes of source. For Anoptic compute passes (stencils via `slide`, reductions, tiled matmul-like passes) it is also a working example of expressing local-memory tiling and work-group hierarchy as nested maps rather than hand-written kernels. The ano and Anoptic bridges are mine; the paper targets OpenCL GPUs only.

## Key ideas

- **Patterns as the IR.** Algorithmic patterns (mapSeq, reduceSeq, id, iterate, slide) plus parallel maps that mirror OpenCL's hierarchy (mapGlb; mapWrg containing mapLcl), address-space patterns (toGlobal/toLocal/toPrivate), layout patterns that compute nothing (split, join, zip, gather, scatter, transpose-like permutations) and vectorisation patterns. User functions are scalar C snippets. Arrays are never indexed explicitly, so races are excluded by construction.
- **Types carry sizes.** A dependent type system tracks array lengths (including the output length of `iterate` as a function of input length and per-iteration change) and value ranges of index variables; this information drives allocation, index generation and control-flow simplification.
- **Allocate only where data changes.** Memory is allocated for functions that produce new values; layout patterns allocate nothing.
- **Views.** Walking the IR, each layout pattern pushes a view (split, join, zip, gather, ...) describing how subsequent reads map to underlying memory; at a user-function access the view stack is folded into one flat index expression, which is then simplified symbolically with algebraic rules that need the known value ranges (for example x/y = 0 and x mod y = x when x < y, and (x/y)·y + x mod y = x); a strided matrix transpose collapses to the index a human would write. This is the big win in the evaluation.
- **Barrier elimination and control-flow simplification.** A barrier is emitted after each mapLcl by default and removed when consecutive mapLcl calls have no split/join/gather/scatter between them (the only ways data can be shared), or across the two branches of a zip. When the compiler can infer from types whether a map has at least as many threads as elements, the default for-loop collapses to a conditional or straight-line code; `iterate` is emitted with double buffering (two pointers swapped per iteration).
- **Evaluation.** 12 hand-optimised OpenCL kernels (N-Body ×2, MD, K-Means, NN, MRI-Q, convolution, ATAX, GEMV, GESUMMV, MM ×2) on an AMD Radeon R9 295X2 and an Nvidia GTX Titan Black: generated code is on average within 5% of the hand-written kernels; with none of the paper's optimisations it averages half the baseline; Lift programs are up to 45× shorter than the OpenCL (768 lines for the optimised MM).

## Caveats

The paper compiles low-level Lift IL in which the optimisation choices (tiling, memory spaces, vector widths) are already made, by hand here or by the rewrite-rule search of the authors' ICFP 2015 paper; it does not show how to find good mappings automatically. Comparisons are against ported reference kernels on two 2014-era GPUs, timing kernels only (no transfers), single precision. OpenCL-only; no CUDA, Vulkan or CPU backend is evaluated. Barrier elimination and control-flow simplification had little measured effect except on one AMD N-Body case. The dependent size types limit the IR to statically shaped, regular data; irregular or nested-ragged data are outside its scope.

## Links

- Accepted-version PDF (Glasgow Enlighten, as read): https://eprints.gla.ac.uk/146596/1/146596.pdf
- Enlighten record: https://eprints.gla.ac.uk/146596/
- DOI (CGO 2017): https://doi.org/10.1109/CGO.2017.7863730
- Lift compiler source: https://github.com/lift-project/lift
