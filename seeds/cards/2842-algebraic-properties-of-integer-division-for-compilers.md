---
title: "Algebraic Properties of Integer Division for Compilers"
authors:
  - "Xiang Gao"
year: 2026
venue: "arXiv preprint (cs.PL; cs.SC), 6 Dec 2026"
arxiv: "2612.09449"
doi: null
source: "https://arxiv.org/abs/2612.09449"
version_reviewed: "v1"
topics:
  - "integer-arithmetic"
  - "division-conventions"
  - "peephole-rewrites"
  - "index-simplification"
  - "lean-formalization"
  - "compiler-soundness"
  - "gpu-tensor-compilers"
seed_rank: 2842
seed_batch: "craft-2026-12-09"
reviewed: "2026-12-09"
pool: "languages"
relevance_score: 7
lineage: integer-division-by-constants
see:
  - 2307-division-by-invariant-integers-using-multiplication
cites:
  - title: "The Euclidean Definition of the Functions div and mod"
    url: "https://doi.org/10.1145/128861.128862"
    year: 1992
    arxiv: null
    doi: "10.1145/128861.128862"
  - title: "Strength Reduction of Integer Division and Modulo Operations (MIT-LCS-TM-600)"
    url: "https://publications.csail.mit.edu/lcs/pubs/pdf/MIT-LCS-TM-600.pdf"
    year: 1999
    arxiv: null
    doi: null
  - title: "Integer Division (nvFuser technical documentation)"
    url: "https://github.com/NVIDIA/Fuser/blob/a85ee922ec76dee9e3dc3be493ffdc52341fd5d2/doc/math/integer-division.md"
    year: 2024
    arxiv: null
    doi: null
---

# Algebraic Properties of Integer Division for Compilers

## One-sentence takeaway

This paper is a Lean-proved catalogue of fourteen law families for quotient and remainder under Euclidean, truncating, floor and ceiling division, each with exact side conditions. The author used it to audit LLVM, MLIR, TVM, GCC, HotSpot and Binaryen, which produced 30 proposed changes: 8 correctness repairs where guards were too weak and 22 optimizations where guards were stronger than the maths needs. The same laws drive nvFuser's index simplifier, giving 6.10× on one FP16 matmul kernel.

## Why it matters here

Index arithmetic is where array-language and GPU compilers live. Examples include linearised thread ids turned back into coordinates, tiled and swizzled layouts, and bounds predicates. ano's lowering, and any compute-shader codegen in Anoptic, will want `(8i + 7) / 8 → i`-style rewrites, which are sound only when `i ≥ 0`. This paper supplies the exact conditions per division convention, and a Lean package we could import rather than rederive. It also shows the failure mode concretely. Mature compilers encode these rules one at a time with ad-hoc guards. Some are wrong; one is a shader-array flattening pass in LLVM's DirectX backend. Many are needlessly conservative. A table-driven simplifier whose rewrites carry their theorem conditions as fact checks (the nvFuser design) is the model to copy. It pairs with the Futhark soundness bug in this batch: both are about facts silently licensing a rewrite.

## Key ideas

- **One reference, four conventions.** Unrounded rational division is the common reference. Each law family records what survives rounding, which conditions restore an identity, and what replaces it when it fails. For example, ceiling division breaks additivity: (1+1)/C 2 = 1 ≠ 2.
- **Exact conditions rather than sufficient tests.**
  - *Addition without carry (Thm 2.5):* (a+b)/d = a/d + b/d iff the remainder sum u satisfies |u| < |d|. Truncation additionally needs sameSign(u, a+b).
  - *Remainder of a sum (Thm 2.8):* holds unconditionally for E/F/C. Truncation needs sameSign(a+b, s) or d | (a+b); the counterexample is (4, −2, 3).
  - The paper strengthens prior sufficient sign conditions to necessary-and-sufficient ones.
- **Audit by specification.** Each compiler rule's guard is compared with the theorem condition, which turns "is this safe?" into a checkable comparison. Examples:
  - **MLIR affine loop fusion** (`detectAsMod`) dropped `mod` after checking only an upper bound. With r ∈ [−4, −1], this gives the wrong fusion slice and an out-of-bounds access.
  - **LLVM's DirectX backend** divided byte offsets before adding them while flattening nested shader arrays. With offsets 4i+1 and 3 it picks element 0 instead of 1, violating the no-carry condition.
  - **LLVM InstCombine** requires d | c to distribute signed division over X·d + c, but Thm 2.6 gives a second exact case. That is a missed optimization.
- **Catalogue-driven simplifier.** In nvFuser, selected truncating laws become rewrites and their conditions become fact checks against assumptions. This exposes linear dependence of shared-memory addresses on loop indices, so index hoisting can move invariant bases out of loops. Measured on an RTX 4090: 8.50 µs with the six division-related passes vs 51.8 µs without them. The paper also ablates compile time.
- **Artifact.** Lean 4 (pinned 4.35.0) + mathlib proofs, published at github.com/zasdfgbnm/int-div. The ancillary artifact contains patches, regression tests and reproducers for all 30 changes.

## Caveats

- Single author, v1 preprint. The 30 changes had not been submitted upstream at the time of writing, so none is maintainer-confirmed.
- The author notes that the 8 "repairs" include wrong analysis facts and interface semantics. They are not 8 observed miscompilations.
- The audit is explicitly non-exhaustive.
- The GPU speedups are nvFuser-specific; 6.10× is one matmul shape, and other kernels show smaller gains (e.g. 1.14×).
- That this applies to ano and Anoptic is my inference.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.09449
- PDF: https://arxiv.org/pdf/2612.09449
- Lean package: https://github.com/zasdfgbnm/int-div
- nvFuser (NVIDIA Fuser) repository: https://github.com/NVIDIA/Fuser
