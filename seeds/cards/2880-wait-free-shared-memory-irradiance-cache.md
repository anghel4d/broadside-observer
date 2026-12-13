---
title: "Wait-Free Shared-Memory Irradiance Cache"
authors:
  - "Piotr Dubla"
  - "Kurt Debattista"
  - "Luís Paulo Santos"
  - "Alan Chalmers"
year: 2009
venue: "Eurographics Symposium on Parallel Graphics and Visualization (EGPGV 2009), pp. 57–64"
arxiv: null
doi: "10.2312/EGPGV/EGPGV09/057-064"
source: "https://diglib.eg.org/server/api/core/bitstreams/a7aa682c-f48a-4d1c-87e4-eb9c12f9ec09/content"
version_reviewed: "Eurographics Digital Library PDF (8 pages), read in full: introduction (1), related work on shared and distributed irradiance caches and on lock-free/wait-free synchronisation (2), the sequential, lock-based, local-write and wait-free algorithms with Listings 1–6 (3), still-image and 100-frame animation results on five scenes with Table 1 and Figures 1–3 (4), conclusions and future work (5)"
topics:
  - "irradiance-caching"
  - "wait-free"
  - "lock-free"
  - "compare-and-swap"
  - "fetch-and-add"
  - "octree"
  - "global-illumination"
  - "multithreaded-rendering"
seed_rank: 2880
seed_batch: "archive-2026-12-14"
reviewed: "2026-12-14"
pool: "engines"
relevance_score: 6
lineage: irradiance-cache
cites:
  - title: "A Ray Tracing Solution for Diffuse Interreflection"
    url: "https://doi.org/10.1145/378456.378490"
    year: 1988
    arxiv: null
    doi: "10.1145/378456.378490"
  - title: "Radiance Caching for Efficient Global Illumination Computation"
    url: "https://doi.org/10.1109/TVCG.2005.83"
    year: 2005
    arxiv: null
    doi: "10.1109/TVCG.2005.83"
  - title: "An approximate global illumination system for computer generated films"
    url: "https://doi.org/10.1145/1015706.1015748"
    year: 2004
    arxiv: null
    doi: "10.1145/1015706.1015748"
  - title: "Temporally Coherent Irradiance Caching for High Quality Animation Rendering"
    url: "https://doi.org/10.1111/j.1467-8659.2005.00865.x"
    year: 2005
    arxiv: null
    doi: "10.1111/j.1467-8659.2005.00865.x"
  - title: "Ray tracing deformable scenes using dynamic bounding volume hierarchies"
    url: "https://doi.org/10.1145/1189762.1206075"
    year: 2007
    arxiv: null
    doi: "10.1145/1189762.1206075"
see:
  - "1041-a-ray-tracing-solution-for-diffuse-interreflection"
  - "2676-radiance-caching-for-efficient-global-illumination-computation"
---

# Wait-Free Shared-Memory Irradiance Cache

## One-sentence takeaway

A shared irradiance-cache octree that only ever grows can be made lock-free for readers and writers with two atomics: `fetch_and_add` on a node's record count to claim a unique slot (readers scan records until the first NULL, so half-written slots are never seen), and a single `compare_and_swap` to attach a fully built new child subtree (the loser frees its subtree and drops its sample); on 8 cores this beat a global lock (6.66× vs 5.38× average speedup on still frames, 5.52 vs 1.3 fps on a Cornell walkthrough) and per-thread caches merged at frame end (4.71×), with under 0.3% of samples discarded.

## Why it matters here

This is a small, concrete pattern for any append-only spatial cache that many workers read and write within one frame, in my reading: Anoptic's surfel/probe caches, a shared pathfinding or visibility memo for GRID COMMAND, or a radiance-cache lookup on the CPU side. The three-way comparison is the useful part: a lock serialises the frequent reads (fatal once caches are warm), per-thread caches avoid synchronisation but redo work because nothing is shared within a frame, and the publish-by-CAS plus claim-by-XADD design keeps reads as cheap as single-threaded code. The same "build privately, publish with one CAS, losers discard" rule appears in many lock-free trees; this paper is a clean graphics instance with numbers. The engine uses are mine.

## Key ideas

- **The cache.** Ward's irradiance cache (1041) stores sparse indirect-diffuse samples in an octree and interpolates nearby ones; it is consulted far more often than written, and in parallel renderers it must be shared or threads recompute each other's samples.
- **Lock-based (LCK).** Lock around lookups and inserts, sample the hemisphere outside the lock. Lock wait grows sharply from 2 to 8 threads because every range search is serialised.
- **Local write (LW).** Read the global cache and a per-thread cache, write only locally, merge sequentially at frame end (a barrier). The merge is cheap, but there is no sharing within a frame, so more samples are computed (about 4,400 vs 2,400–2,700 for the shared variants on the Cornell still), and memory grows with thread count.
- **Wait-free (WF).** Append: `index = XADD(&head); records[index] = sample`, with all slots NULL-initialised and readers stopping at the first NULL rather than at `head`. New child: build the subtree under a temporary pointer, then `CAS(children[xyz], NULL, temp)`; on failure free it and discard the sample (it was still used for the current shading point). Memory barriers are paid only on insert, never on lookup.
- **Numbers (dual quad-core Xeon 2.5 GHz, ICC 9.0, own BVH ray tracer, 600×400, empty cache per still).** Over five scenes, 8-thread average speedup was WF 6.66, LCK 5.38, LW 4.71 (Cornell: 6.86, 4.95, 4.64); WF efficiency was 77–92% at 8 threads. In 100-frame camera orbits reusing the cache, excluding frame one, Cornell ran at 5.52 fps (WF), 5.03 (LW) and 1.3 (LCK), and the Conference Room showed the same ordering.

## Caveats

"Wait-free" holds only for this grow-only, static-scene structure: nothing is ever removed (dynamic scenes and record invalidation are explicitly future work), and the per-node record array has a fixed capacity whose overflow handling is not shown. The NULL-terminated publication is correct on x86's strong ordering, but on weaker memory models (ARM, GPUs) the slot store needs release semantics and the reader acquire semantics, which the paper does not discuss (my note). Discarding the loser's sample is cheap here (≤0.3%) but would not be for expensive entries. Results stop at 8 cores, on one in-house renderer, with no SIMD or packet tracing and no comparison to finer-grained locking or reader-writer locks.

## Links

- PDF (Eurographics Digital Library, as read): https://diglib.eg.org/server/api/core/bitstreams/a7aa682c-f48a-4d1c-87e4-eb9c12f9ec09/content
- DOI: https://doi.org/10.2312/EGPGV/EGPGV09/057-064
