---
title: "Scan Primitives for GPU Computing"
authors:
  - "Shubhabrata Sengupta"
  - "Mark Harris"
  - "Yao Zhang"
  - "John D. Owens"
year: 2007
venue: "Graphics Hardware 2007 (SIGGRAPH/Eurographics Workshop on Graphics Hardware), 97–106"
arxiv: null
doi: "10.2312/EGGH/EGGH07/097-106"
source: "https://diglib.eg.org/bitstreams/475b901c-aec7-432b-afac-c1f1b8fa8b26/download"
version_reviewed: "Eurographics Digital Library PDF (10 pages), read for the introduction and motivation, the CUDA primitives and unsegmented scan (2), segmented scan reduce/down-sweep and multi-block structure with the flag representation (2.2–2.3), enumerate/distribute/split/split-and-segment (3), quicksort, CSR sparse matrix-vector multiply and the tridiagonal shallow-water solver (4.1–4.3), results (5) and the conclusion. Pseudocode listings were skimmed"
topics:
  - "parallel-prefix-sum"
  - "segmented-scan"
  - "data-parallel-primitives"
  - "gpu-computing"
  - "quicksort"
  - "sparse-matrix-vector"
  - "tridiagonal-solvers"
  - "array-languages"
seed_rank: 2847
seed_batch: "archive-2026-12-10"
reviewed: "2026-12-10"
pool: "systems"
relevance_score: 8
lineage: blelloch-vector-models
cites:
  - title: "Vector Models for Data-Parallel Computing"
    url: "https://www.cs.cmu.edu/~guyb/papers/Ble90.pdf"
    year: 1990
    arxiv: null
    doi: null
  - title: "Prefix Sums and Their Applications"
    url: "https://www.cs.cmu.edu/~guyb/papers/Ble93.pdf"
    year: 1990
    arxiv: null
    doi: null
  - title: "Scan Primitives for Vector Computers"
    url: "https://doi.org/10.1109/SUPERC.1990.130084"
    year: 1990
    arxiv: null
    doi: "10.1109/SUPERC.1990.130084"
  - title: "Parallel Prefix Sum (Scan) with CUDA"
    url: "https://developer.download.nvidia.com/compute/cuda/1.1-Beta/x86_website/projects/scan/doc/scan.pdf"
    year: 2007
    arxiv: null
    doi: null
  - title: "A Programming Language"
    url: null
    year: 1962
    arxiv: null
    doi: null
see:
  - "1666-vector-models-for-data-parallel-computing"
  - "1571-prefix-sums-and-their-applications"
  - "1602-parallel-prefix-sum-scan-with-cuda"
  - "2827-a-parallel-algorithm-for-the-efficient-solution-of-a-general-class-of-recurrence-equations"
---

# Scan Primitives for GPU Computing

## One-sentence takeaway

This paper brings Blelloch's *segmented* scan to CUDA. It extends the work-efficient reduce/down-sweep scan with head flags and a partial-OR tree, factors it across thread blocks with a second-level segmented scan, and builds enumerate, distribute, split and split-and-segment on top. With those it shows GPU quicksort as recursive split-and-segment, CSR sparse matrix–vector multiply as a backward segmented sum, and a tridiagonal shallow-water solver that reuses scan's communication pattern. Segmented scan cost about 3× unsegmented (2.61 ms against 0.79 ms for 1M elements on a GeForce 8800 GTX).

## Why it matters here

For ano this is the bridge between the APL/Blelloch vocabulary (scan "first proposed as part of APL", in the paper's words) and how it actually runs on a GPU. Nested or ragged arrays in an array language lower naturally to flat data plus segment flags, and this paper is the worked, measured version of that lowering, including the ugly parts: packing flags without atomics, a partial-OR tree that must be saved and reloaded across blocks, and uncoalesced backward scans. The quicksort and SpMV recipes are templates for ano primitives (grade/sort-by-segment, per-row reduce). For Anoptic and the RTS, enumerate/split/pack are the stream-compaction building blocks behind GPU culling and per-cell bucketing. It also fills a gap the library has flagged since 09-10: Blelloch's theory (1666, 1571) and Harris's unsegmented CUDA scan (1602) were carded, but the segmented GPU paper had no open copy until the Eurographics Digital Library one used here. The ano and RTS mappings are my reading.

## Key ideas

- **Unsegmented base.** Exclusive scan with any associative ⊕ in two passes over a balanced tree, reduce (up-sweep) and down-sweep, O(n) work, in shared memory per block, plus a top-level scan of block sums. Inclusive scan is exclusive scan plus the input. Backward scans reverse on load.
- **Segmented scan.** The reduce phase carries a partial-OR of head flags alongside partial sums: if the right child's flag is set, its value passes through unmodified. The down-sweep needs the original flags *and* the partial-OR tree (hence three inputs). Multi-block: run reduce on all blocks, save the partial-sum and partial-OR trees to global memory, segmented-scan the block results, reload and down-sweep. Flags are bytes striped across 32 contiguous 4-byte words (four flags per word, matched to the 32-thread warp), because CUDA then lacked shared-memory atomics for bit packing.
- **Derived primitives.** *Enumerate* (count of trues to the left, which is the scatter address for pack). *Distribute* (copy a segment head to the whole segment, via a segmented inclusive scan of a zeroed vector). *Split* (falses left, trues right, stable) with one enumerate instead of Blelloch's two, using `addr = e ? f : id − f + NF`. *Split-and-segment* in two scans instead of three.
- **Applications.** *Quicksort*: the pivot is the first element of each segment; distribute it, compare (alternating `<=` and `<` passes), split-and-segment, and repeat until a global reduction says the data is sorted. *SpMV* in CSR (value, column index, rowPtr): multiply by gathered `x`, then a backward segmented sum per row; 215 MFLOPS on the 3242×3242 "raefsky2" matrix against oski's 522 (Pentium 4) and 294 (Opteron). *Tridiagonal* cyclic-reduction solver for Kass–Miller shallow water with alternating-direction row/column solves; 1207 steps/s compute-only at 128×128, and 2.3 ms against 27.6 ms for a CPU cyclic-reduction solver at 512×512.
- **Sort numbers (4M 32-bit ints).** GPU global radix 165.0 ms, GPU radix/merge 317.8 ms, CPU STL sort 571.7 ms, CPU quicksort 908.8 ms, GPU quicksort/merge 2050.3 ms. GPU quicksort loses because it is compute- and register-bound (occupancy 1/6 per the profiler).

## Caveats

This is 2007 G80-era CUDA, with 16 kB shared memory, no warp shuffles or shared atomics, and coalescing rules that have since relaxed. Absolute numbers are historical, and modern decoupled-lookback single-pass scans make the multi-block structure obsolete. The authors say plainly that segmented scan was about 3× slower than unsegmented and backward segmented about 2× slower again, that SpMV did not yet match a tuned CPU, and that GPU quicksort was the slowest sort tested. Its point is the formulation. The tridiagonal solver is limited to 512 elements per line in shared memory. What lasts is the algebra (flags, partial-OR tree, split-and-segment), not the kernels.

## Links

- DOI: https://doi.org/10.2312/EGGH/EGGH07/097-106
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/475b901c-aec7-432b-afac-c1f1b8fa8b26/download
- UC Davis IDAV publication page (archived): https://web.archive.org/web/20140903175818/http://graphics.idav.ucdavis.edu/publications/print_pub?pub_id=915
