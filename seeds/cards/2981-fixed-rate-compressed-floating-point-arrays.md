---
title: "Fixed-Rate Compressed Floating-Point Arrays"
authors:
  - "Peter Lindstrom"
year: 2014
venue: "IEEE Transactions on Visualization and Computer Graphics 20(12), pp. 2674–2683"
arxiv: null
doi: "10.1109/TVCG.2014.2346458"
source: "https://www.osti.gov/servlets/purl/1228014"
version_reviewed: "LLNL-JRNL-652576 copy of the IEEE TVCG manuscript hosted by OSTI (12 pages including cover and disclaimer), read in full: compression scheme, lifted transform, embedded coding, caching, results, applications, and discussion"
topics:
  - "floating-point-compression"
  - "zfp"
  - "arrays"
  - "fixed-rate-compression"
  - "random-access"
  - "simulation"
seed_rank: 2981
seed_batch: "archive-2026-12-28"
reviewed: "2026-12-28"
pool: "systems"
relevance_score: 8
lineage: data-layout
cites:
  - title: "Fast and Efficient Compression of Floating-Point Data"
    url: "https://doi.org/10.1109/TVCG.2006.143"
    year: 2006
    arxiv: null
    doi: "10.1109/TVCG.2006.143"
  - title: "Factoring Wavelet Transforms into Lifting Steps"
    url: "https://doi.org/10.1007/BF02476026"
    year: 1998
    arxiv: null
    doi: "10.1007/BF02476026"
  - title: "Adaptive Scalable Texture Compression"
    url: "https://doi.org/10.2312/EGGH/HPG12/105-114"
    year: 2012
    arxiv: null
    doi: "10.2312/EGGH/HPG12/105-114"
see:
  - "396-adaptive-scalable-texture-compression"
---

# Fixed-Rate Compressed Floating-Point Arrays

## One-sentence takeaway

ZFP stores floating-point arrays as independent 4^d blocks of a fixed, user-chosen bit budget, using a cheap lifted orthogonal transform and truncatable embedded coding so that compressed arrays support random reads and writes.

## Why it matters here

Large gridded fields—terrain, volumes, simulation state, lookup tables—are often memory- and bandwidth-bound in Anoptic. ZFP borrows the fixed-rate block idea from GPU texture compression (396) and adapts it to numerical floating-point data with symmetric encode and decode costs. For `ano`, it is a model of an array representation whose storage budget is a parameter and whose access stays block-addressable. The Anoptic/`ano` bridge is mine.

## Key ideas

- **Fixed-rate blocks.** Each block of 4^d values (4×4×4 in 3D) gets the same number of bits, so any block can be located, decoded, and rewritten independently.
- **Block floating point.** Values are aligned to the block's largest exponent, stored uncompressed at the head of the block, and converted to a Q3.60 fixed-point format.
- **Lifted orthogonal transform.** Lindstrom unifies several 4-point transforms under one parameter and picks a near-optimal setting whose lifted implementation costs 6 additions, 4.5 shifts, and 1.5 multiplications per 3D scalar. A coarser constant of 5/4 lets the whole transform run on integer additions and shifts, at some cost in quality.
- **Embedded bit-plane coding.** Coefficients are ordered by sequency and coded one bit plane at a time with group testing over an unbalanced tree. Any prefix of the stream decodes, so rate is chosen by truncation and an existing block can be degraded without recompression.
- **Write-back software cache.** A direct-mapped cache of decompressed blocks, two block layers by default, hides codec cost. On LULESH, halving that cache raised writebacks from 1.18 to 20.9 per block per time step.
- **Reported tradeoffs.** 16× compression or more was often tolerable for visualization and analysis, while about 4× worked inside a running simulation; LULESH at 16 bits per double ended with 0.06% relative error in shock position.

## Caveats

- **Lossy and unbounded.** Fixed-rate mode minimizes RMS error and cannot easily bound the maximum error; a fixed-quality mode requires relaxing the fixed-rate constraint.
- **Regular, smooth grids only.** The scheme targets regularly gridded data with fine-scale smoothness, and very low rates show block artifacts.
- **Software overhead.** The decompressor topped out around 400 MB/s, about an order of magnitude slower than per-core memory bandwidth, and thread safety is listed as future work.

## Links

- PDF (LLNL-JRNL-652576 via OSTI, as read): https://www.osti.gov/servlets/purl/1228014
- OSTI record: https://www.osti.gov/biblio/1228014
- DOI (IEEE Transactions on Visualization and Computer Graphics): https://doi.org/10.1109/TVCG.2014.2346458
