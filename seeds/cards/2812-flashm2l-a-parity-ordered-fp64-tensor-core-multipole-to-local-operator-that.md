---
title: "FlashM2L: A Parity-Ordered FP64 Tensor-Core Multipole-to-Local Operator That Runs the Black-Box FMM Above the FP64 Vector Peak"
authors:
  - "Dezhen Lu"
  - "Runguo Li"
  - "Zixiang Ni"
  - "Yuchen Tang"
  - "Jiaxing Yang"
  - "Jiarui Guo"
year: 2026
venue: "arXiv preprint (cs.DC, cs.MS), 3 Dec 2026"
arxiv: "2612.05388"
doi: null
source: "https://arxiv.org/abs/2612.05388"
version_reviewed: "v1"
topics:
  - "fast-multipole-method"
  - "multipole-to-local"
  - "tensor-cores"
  - "gpu-memory-traffic"
  - "cache-aware-ordering"
  - "ozaki-scheme"
  - "performance-modeling"
seed_rank: 2812
seed_batch: "craft-2026-12-05"
reviewed: "2026-12-05"
pool: "engines"
relevance_score: 8
lineage: fast-multipole
cites:
  - title: "The black-box fast multipole method"
    url: "https://doi.org/10.1016/j.jcp.2009.08.031"
    year: 2009
    arxiv: null
    doi: "10.1016/j.jcp.2009.08.031"
see:
  - "1177-the-black-box-fast-multipole-method"
  - "1184-fast-multipole-methods-on-graphics-processors"
  - "2814-vk-ext-cooperative-vector-vulkan-1-4-370-cross-vendor-per-invocation-matrix"
---

# FlashM2L: A Parity-Ordered FP64 Tensor-Core Multipole-to-Local Operator That Runs the Black-Box FMM Above the FP64 Vector Peak

## One-sentence takeaway

In the black-box FMM, M2L for each target box is a dense sum of 189 small `C_v · M_{t+v}` products. FlashM2L shows that only the *target-centric* form, which keeps `L_t` in registers across all 189 terms, can be compute-bound when operands live in HBM. It derives the tensor-core tiling from register and shared-memory budgets instead of tuning, and stably sorts each class's interaction list by *source parity* so that a wave of CTAs visits each of the 8 parity slabs once. That cuts DRAM traffic 5–14× and puts the FP64 tensor-core (DMMA) operator at 1.05–1.32× the measured FP64 vector peak on GH200, with a further 2.03–2.50× from an INT8 Ozaki-II form at FMM accuracy.

## Why it matters here

The 2026-08-24 thread framed M2L+RC (FMM's multipole-to-local spliced onto radiance cascades) as a Lumen-class GI candidate, and M2L is the step that carries most of the arithmetic. This paper is the best current recipe for making that step a tensor-core kernel rather than a bandwidth-bound loop. Three lessons transfer even though radiance is not 1/r gravity. (1) **Choose the form by arithmetic intensity first.** Per-vector GEMM tops out near K/12 FLOP/B and gather-then-GEMM near K/8, while target-centric accumulation reaches about 189K/8. (2) **Order the interaction list for the cache, not for readability.** Parity sorting is a free reordering of a sum that changes only rounding. For a GI octree, the analogue would be ordering the (sparser, occlusion-pruned) interaction list so that source tiles stay L2-resident. (3) **Low precision is allowed when the method's own error dominates.** An INT8 residue form beats FP64 tensor cores at FMM accuracy, and GI tolerances are far looser than that, so FP16/INT8 matrix paths (see VK_EXT_cooperative_vector, card 2814) are the natural target. These mappings to RC are my reading; the paper is about the FP64 1/r bbFMM.

## Key ideas

- **Structure.** On a uniform octree level, `L_t += Σ_{v∈I(t)} C_v M_{t+v}` with |I(t)| = 189. The list depends only on the octant class of t (8 classes, 316 distinct vectors). bbFMM ranks for 1/r are r = 34…173 for n = 4…8 Chebyshev nodes, and the kernel pads K to a multiple of 8 ("free rank": you can keep more singular values at the same M2L cost).
- **The operator.** A CTA of 16 warps owns targets of one class. Each warp owns an m16 tile of 16 targets and up to 11 n8 output tiles (88 accumulator registers). `C_v` is pre-packed in fragment order and streamed into shared memory with `cp.async`, double-buffered. A fragments come from L2 one k-step ahead. Two budget rules reproduce all seven tilings the pilots had found by hand.
- **Parity-ordered sum.** The rows `{t+v}` for one v all lie in one parity slab of N/8 boxes. The original dz/dy/dx loop alternates parity and cycles through up to 8 slabs. Sorted by parity, a wave touches each slab once, so DRAM traffic is about 8S per class, independent of L2 size once one slab fits. Measured reads were 1.03–1.31× the model's prediction.
- **Whole FMM.** In the authors' own preregistered FP64 bbFMM, swapping DFMA M2L kernels for FlashM2L speeds up evaluation by 1.2–1.5×.
- **Method.** Predictions were frozen before the runs, and an appendix ledger lists every criterion with its outcome, failures included (e.g. the 32,768-box control failed for K ≤ 64, with an L1 explanation the authors mark post hoc).

## Caveats

Results are for FP64, the 1/r kernel and GH200 (Hopper DMMA) only, mostly on a uniform periodic tree with random operators and expansions; the whole-FMM test uses the authors' own code, explicitly "not a production code". Radiance transfer would have an occlusion-pruned, non-uniform interaction list, so the fixed 189-term structure and the parity argument do not carry over directly. For spherical-harmonic FMMs the authors estimate dense products cost about 2.4× the multiply-adds of rotate–translate–rotate, so beating the vector peak is not enough there. I found no public code release in the paper. "Above the vector peak" is an operator-level claim, not a whole-application speedup.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.05388
- PDF: https://arxiv.org/pdf/2612.05388
- Fong & Darve, The black-box fast multipole method (2009): https://doi.org/10.1016/j.jcp.2009.08.031
