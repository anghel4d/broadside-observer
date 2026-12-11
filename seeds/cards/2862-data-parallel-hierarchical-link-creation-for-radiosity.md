---
title: "Data-Parallel Hierarchical Link Creation for Radiosity"
authors:
  - "Quirin Meyer"
  - "Christian Eisenacher"
  - "Marc Stamminger"
  - "Carsten Dachsbacher"
year: 2009
venue: "Eurographics Symposium on Parallel Graphics and Visualization (EGPGV 2009), 65–70"
arxiv: null
doi: "10.2312/EGPGV/EGPGV09/065-070"
source: "https://diglib.eg.org/bitstreams/8d459713-d04a-468a-b27c-4a216ab9626b/download"
version_reviewed: "Eurographics Digital Library PDF (6 pages), read in full: introduction and related work (1–2), breadth-first link refinement with oracle/scan/refine kernels (3.1), compact patch hierarchy, topology and link recoding with bin search (3.2), link reduction for Implicit Visibility (3.3), results with Tables 1–2 (4), discussion of performance, CUDA atomics, quality and link push-down (5), conclusion (6)"
topics:
  - "hierarchical-radiosity"
  - "antiradiance"
  - "implicit-visibility"
  - "data-parallel-primitives"
  - "parallel-prefix-sum"
  - "gpu-computing"
  - "global-illumination"
seed_rank: 2862
seed_batch: "archive-2026-12-12"
reviewed: "2026-12-12"
pool: "graphics"
relevance_score: 7
lineage: hierarchical-radiosity
cites:
  - title: "Implicit visibility and antiradiance for interactive global illumination"
    url: "https://doi.org/10.1145/1276377.1276453"
    year: 2007
    arxiv: null
    doi: "10.1145/1276377.1276453"
  - title: "Interactive Global Illumination Using Implicit Visibility"
    url: "https://doi.org/10.1109/PG.2007.37"
    year: 2007
    arxiv: null
    doi: "10.1109/PG.2007.37"
  - title: "Vector Models for Data-Parallel Computing"
    url: "https://www.cs.cmu.edu/~guyb/papers/Ble90.pdf"
    year: 1990
    arxiv: null
    doi: null
  - title: "Parallel Prefix Sum (Scan) with CUDA"
    url: "https://developer.download.nvidia.com/compute/cuda/1.1-Beta/x86_website/projects/scan/doc/scan.pdf"
    year: 2007
    arxiv: null
    doi: null
  - title: "A Rapid Hierarchical Radiosity Algorithm"
    url: "https://doi.org/10.1145/122718.122740"
    year: 1991
    arxiv: null
    doi: "10.1145/122718.122740"
see:
  - "2818-implicit-visibility-and-antiradiance-for-interactive-global-illumination"
  - "1068-a-rapid-hierarchical-radiosity-algorithm"
  - "2830-fast-and-accurate-hierarchical-radiosity-using-global-visibility"
  - "2847-scan-primitives-for-gpu-computing"
  - "1602-parallel-prefix-sum-scan-with-cuda"
  - "2850-a-n-log2-n-radiosity-method-for-global-illumination-with-provably-convergent-negative-light-occlusion"
---

# Data-Parallel Hierarchical Link Creation for Radiosity

## One-sentence takeaway

Hierarchical radiosity's recursive "oracle: link these two patches or subdivide?" step becomes a breadth-first, data-parallel loop over a queue of links — an oracle kernel decides and sizes each link's refinement, a prefix scan turns sizes into output slots, a refine kernel writes the children, and a perfect quadtree of marks plus another scan yields a compact patch hierarchy — which, for visibility-free formulations (Antiradiance, Implicit Visibility), builds up to about 50 M links/s on a GTX 260 and lets a fully dynamic Cornell box rebuild links every frame at 30–40 fps.

## Why it matters here

The library already has the Antiradiance/Implicit Visibility formulation (2818) and the hierarchical-radiosity line (1068, 2830); this paper is the missing "how do you build the link structure on a GPU every frame" piece, and its answer is the scan-based compaction vocabulary of 2847/1602. For the M2L+RC thread this is the practical template for rebuilding an interaction list (which cell talks to which, at what level) per frame with flat arrays, scans and atomics rather than recursion — exactly the shape an FMM-style or cascade-style GI pass needs when geometry moves. That mapping, and the suggestion that ano-style scan/scatter primitives are enough to express it, are this card's reading, not the authors'.

## Key ideas

- **Setup.** Antiradiance and Implicit Visibility discretize directions into `n` bins per patch (64–512 typical) and avoid explicit visibility tests during linking; each link moves light from one sender bin to one receiver bin. Previously their link hierarchies were built sequentially on the CPU.
- **Breadth-first refinement.** Links are pairs of quadtree coordinates in a queue. *Oracle*: per link, decide whether and how to split (split while a partner's solid angle exceeds the bin solid angle `Ωbin`, stopping at a minimum patch area `Amin`) and how much storage the result needs. *Scan* converts sizes to indices. *Refine* writes child links there. Iterate until nothing splits. One thread per link, no shared memory.
- **Compact hierarchy.** Linked patches (and their parents) are marked in a perfect quadtree stored breadth-first (`TREE`, one int per node); a scan maps marked nodes into a compact hierarchy that alone stores the 4 kB-per-node bin arrays (256 bins). Links are then *recoded* to global bin indices with a form factor; a hierarchical bin search was over 3× faster than linear for 256 bins.
- **Link reduction (Implicit Visibility).** Keep only the shortest link per receiver bin: write distances with `atomicMin`, mark longer links, stream-compact them away. Instead of Dong et al.'s extra consistency pass, the push phase compares stored minimum lengths and propagates the parent's light only where the parent's link is shorter.
- **Numbers (GTX 260, CUDA 2.1).** About 50 M links/s for Antiradiance and 15 M links/s for Implicit Visibility. Largest case (256 bins, `Amin` 1/1024 m², ~21 k patches): 24.2 ms for 1,088 k Antiradiance links (oracle 5.5, scan 1.2, refine 8.0, mark 2.9, topology 0.3, recode 5.1, bin search 1.2 ms) and 29.8 ms for 411 k Implicit Visibility links including reduction; about 83 MB for patches and 32 MB for links. Merely uploading 1 M CPU-built links took 13.2 ms. Global atomics were only about 15% slower than non-atomic versions, and the CUDA global light-exchange pass ran almost 5× faster than OpenGL blending on the same card (the authors call that comparison not entirely fair). Pushing receiver ends down one or two levels quadruples link count but only doubles link-creation time and less than doubles transport time, and reduces banding, so fewer patches give comparable quality (their Figure 7 pairs 21 k patches at 13 fps with 7.6 k pushed-down patches at 30 fps).

## Caveats

The only test scene is a closed Cornell box with flat faces, chosen to expose artifacts, so scalability to real game geometry is untested; link counts are compared to no prior GPU builder because none existed. It relies on visibility-free formulations — Implicit Visibility showed sharp quantization artifacts and Antiradiance over-blurs — so it does not remove hierarchical radiosity's visibility problem, only the build cost. Bin memory dominates (5.4 M bins for 411 k links in one case), and the antiradiance accumulation used integer atomics whose range happened to suffice. 2009 GPU numbers are historical; the structure (oracle → scan → scatter, per frame) is what transfers (my reading).

## Links

- DOI: https://doi.org/10.2312/EGPGV/EGPGV09/065-070
- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/bitstreams/8d459713-d04a-468a-b27c-4a216ab9626b/download
