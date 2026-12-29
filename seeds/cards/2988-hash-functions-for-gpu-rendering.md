---
title: "Hash Functions for GPU Rendering"
authors:
  - "Mark Jarzynski"
  - "Marc Olano"
year: 2020
venue: "Journal of Computer Graphics Techniques (JCGT) Vol. 9, No. 3, pp. 21-38"
arxiv: null
doi: null
source: "https://jcgt.org/published/0009/03/02/"
version_reviewed: "JCGT page abstract and paper.pdf §Conclusion (revised 2020-10-23)"
topics:
  - "vulkan-realtime-rendering"
  - "mesh-shaders-gpu-driven"
  - "procedural-content-codegen"
seed_rank: 2988
seed_batch: "craft-2026-12-29"
reviewed: "2026-12-29"
pool: "graphics"
relevance_score: 9
lineage: gpu-random-numbers
cites: []
see: []
---

# Hash Functions for GPU Rendering

## One-sentence takeaway
Jarzynski and Olano test a large set of GPU hash functions for both TestU01 quality and GPU speed, map the Pareto frontier, and give a short pick list by input/output dimension: pcg for 1→1, pcg3d / pcg4d for multi-dimensional input and output, and xxhash32 when quality matters most.

## Why it matters here
Anoptic needs stateless per-pixel, per-instance and per-cell randomness everywhere: stochastic sampling, dithering, procedural placement and GRID COMMAND map noise. This paper settles which hash to use without guessing. It also gives a ready warning: plain LCG, nested LCG and xorshift128 are the fastest but too poor in quality to use without extra scrambling.

## Key ideas
- Treat the GPU "PRNG" as a hash of neighbouring seeds (pixel coords, frame index), not a stateful sequential generator. Chained PRNGs such as city, murmur3 and ranlim32 do well sequentially but fall short when they get neighbouring seeds in parallel.
- Quality is measured with TestU01 batteries and speed with GPU benchmarks. Only the hashes on the Pareto frontier are recommended.
- Exemplar sets, fastest to best: 1→1 iqint1, pcg, xxhash32, pcg3d, pcg4d; 2→1 iqint3, xxhash32 multibyte2, pcg3d, pcg4d; 3→1 pcg3d16, xxhash32 multibyte3, pcg3d, pcg4d; 4→1 xxhash32 multibyte4, pcg4d; N→N pcg3d, pcg4d.
- The paper adds a new class of hash tuned for multi-dimensional input and output (the pcg3d / pcg4d family) at the high-quality end.
- Supplemental material has test results and shader code for every hash.

## Caveats
- From 2020. The future-work section notes that PractRand is a stricter suite than TestU01, so the quality ranking could move.
- Timings come from the GPUs of the time. Re-benchmark the shortlist on our target hardware before fixing a default.
- Quality here means statistical randomness. Low-discrepancy or blue-noise needs (sampling) are a separate problem (see card 2984 on the Sobol sequence).

## Links
- Paper page: https://jcgt.org/published/0009/03/02/
- PDF: https://jcgt.org/published/0009/03/02/paper.pdf
