---
title: "Coherent Hierarchical Culling: Hardware Occlusion Queries Made Useful"
authors:
  - "Jiří Bittner"
  - "Michael Wimmer"
  - "Harald Piringer"
  - "Werner Purgathofer"
year: 2004
venue: "Computer Graphics Forum 23(3) (Eurographics 2004), pp. 615–624"
arxiv: null
doi: "10.1111/j.1467-8659.2004.00793.x"
source: "https://www.cg.tuwien.ac.at/research/publications/2004/Bittner-2004-CHC/Bittner-2004-CHC-Paper.pdf"
version_reviewed: "TU Wien author PDF (10 pages), read in full: Sections 1–3 (hardware occlusion queries & stop-and-wait stalls), Section 4 (CHC algorithm, termination vs. opened nodes, FIFO query queue, front-to-back kD-tree traversal, Figure 2 pseudocode), Section 5 (conservative/approximate optimizations & stall elimination), Sections 6–7 (Teapots, City, Power Plant walkthrough benchmarks, Table 1, Figures 5–7, conclusions)"
topics:
  - "occlusion-culling"
  - "visibility"
  - "real-time-rendering"
  - "gpu-rendering"
  - "spatial-coherence"
  - "temporal-coherence"
seed_rank: 2930
seed_batch: "archive-2026-12-20"
reviewed: "2026-12-20"
pool: "graphics"
relevance_score: 9
lineage: visibility-culling
cites:
  - title: "Hierarchical Z-Buffer Visibility"
    url: "https://doi.org/10.1145/166117.166147"
    year: 1993
    arxiv: null
    doi: "10.1145/166117.166147"
  - title: "Visibility Culling using Hierarchical Occlusion Maps"
    url: "https://doi.org/10.1145/258734.258781"
    year: 1997
    arxiv: null
    doi: "10.1145/258734.258781"
  - title: "Exploiting Coherence in Hierarchical Visibility Algorithms"
    url: "https://doi.org/10.1002/vis.263"
    year: 2001
    arxiv: null
    doi: "10.1002/vis.263"
see:
  - "144-hierarchical-z-buffer-visibility"
  - "1432-visibility-culling-using-hierarchical-occlusion-maps"
  - "479-masked-software-occlusion-culling"
---

## One-sentence takeaway

Bittner et al. eliminate the CPU stalls and query explosion of naive hardware occlusion queries by exploiting temporal visibility coherence—testing only the prior frame's termination frontier while interleaving asynchronous FIFO query polling with rendering of previously visible leaves.

## Why it matters here

Even in modern Vulkan GPU-driven / two-phase Hi-Z culling pipelines for Anoptic, the core temporal-coherence insight of CHC—assume last frame's visible geometry stays visible to seed the depth buffer immediately, skip re-testing previously opened interior nodes, and hide visibility-query latency behind useful drawing—remains the foundational design pattern for real-time occlusion culling in dense RTS and city scenes.

## Key ideas

- **Test only the prior frame's termination frontier.** Partition the spatial hierarchy (kD-tree or BVH) into *opened* interior nodes (`O_{i-1}`, visible last frame) and *termination* nodes (`T_{i-1}`, visible leaves plus roots of invisible subtrees). In frame `i`, traverse front-to-back, skip issuing queries on `O_{i-1}`, and issue occlusion queries only at `T_{i-1}`, slashing query count.
- **Render previously visible leaves immediately, queue queries asynchronously.** Previously visible leaves are rendered right away without waiting for their new occlusion query result—both keeping the GPU fed and populating the depth buffer as occluders for later queries—while all issued queries enter a FIFO `QueryQueue`.
- **Interleaved non-blocking polling.** Before popping the next traversal node, the loop drains any completed queries at the head of `QueryQueue` (`ResultAvailable`); only when a previously invisible node becomes visible does it pull visibility up to its ancestors (`PullUpVisibility`) and push its children for traversal.
- **Near-ideal speedups with minimal overdraw.** Across three walkthroughs (Teapots, City, and the 12M-triangle Power Plant), CHC achieves **4.6×, 4.0×, and 4.7×** average speedup over view-frustum culling and **2.0×, 2.6×, and 1.6×** over hierarchical stop-and-wait queries—within **1.1×, 1.7×, and 1.2×** of an oracle ideal culler—while practically eliminating CPU wait stalls at the cost of only 1.4–9% extra triangles.

## Caveats

Because previously visible leaves are rendered speculatively before their current-frame query finishes, a leaf that just became occluded suffers one frame of unnecessary rendering (bounded overdraw, zero visual popping). Conversely, when many previously invisible nodes suddenly become visible (e.g., rapid camera rotation or popping above a city skyline), the traversal can still fall back to waiting on `QueryQueue` if the traversal stack empties first. On modern Vulkan/DX12 engines, CPU-driven per-node hardware occlusion queries have largely been superseded by GPU-driven Hi-Z compute culling (and later CHC++ batching), though the two-phase temporal reprojection idea carries over directly.

## Links

- TU Wien author PDF: https://www.cg.tuwien.ac.at/research/publications/2004/Bittner-2004-CHC/Bittner-2004-CHC-Paper.pdf
- TU Wien publication page: https://www.cg.tuwien.ac.at/research/publications/2004/Bittner-2004-CHC/
- DOI (CGF / Eurographics 2004): https://doi.org/10.1111/j.1467-8659.2004.00793.x
