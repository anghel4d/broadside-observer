---
title: "Split Radiance Cascades in WebGPU: pmndrs/gi's rebuild, audited against the paper and the authors' Chandra source"
authors:
  - "DennisSmolek (GitHub)"
  - "pmndrs/gi contributors"
year: 2026
venue: "GitHub pmndrs/gi (MIT): docs/radiance-cascades/divergence.md (rewritten 27 Nov 2026), chandra.md, PLAN.md; tracking issue #160 (closed 1 Dec 2026); repository active through 7 Dec 2026"
arxiv: null
doi: null
source: "https://github.com/pmndrs/gi/blob/main/docs/radiance-cascades/divergence.md"
version_reviewed: "web, main branch as fetched 2026-12-07"
topics:
  - "radiance-cascades"
  - "split-rc"
  - "webgpu"
  - "wgsl"
  - "sparse-probes"
  - "gpu-hash-tables"
  - "float-atomics"
  - "implementation-audit"
seed_rank: 2825
seed_batch: "craft-2026-12-07"
reviewed: "2026-12-07"
pool: "graphics"
relevance_score: 7
lineage: radiance-cascades
cites:
  - title: "Split Radiance Cascades: Real-Time Global Illumination via Sparse Radiance Probes"
    url: "https://arxiv.org/abs/2607.20384"
    year: 2026
    arxiv: "2607.20384"
    doi: null
  - title: "Chandra (authors' Rust implementation of Split Radiance Cascades)"
    url: "https://github.com/entropylost/chandra"
    year: 2026
    arxiv: null
    doi: null
  - title: "WebGPU Radiance Cascades for three.js (zalo, PR #35349)"
    url: "https://github.com/mrdoob/three.js/pull/35349"
    year: 2026
    arxiv: null
    doi: null
see:
  - "208-split-radiance-cascades-real-time-global-illumination-via-sp"
  - "005-radiance-cascades-a-novel-approach-to-calculating-global-ill"
  - "2813-webgpu-futhark-on-your-gpu-in-your-browser-experimental-webgpu-backend-merg"
---

# Split Radiance Cascades in WebGPU: pmndrs/gi's rebuild, audited against the paper and the authors' Chandra source

## One-sentence takeaway

pmndrs/gi, an MIT-licensed "global illumination for the modern web" library, removed its first Radiance Cascades solver on 27 Nov 2026 and rebuilt it as Freeman and Sannikov's Split RC (card 208). The record of that work is effectively a part-by-part implementation spec for the paper. It has a checklist of what the paper fixes, a 16-row diff of the old solver against the paper (12 rows differed), a table of what WebGPU forces, and a table of every place the rebuild departs from the paper's text, each with a reason and usually a measurement. There is also a reproducible capture of the authors' own CUDA/OptiX implementation (Chandra) to compare against.

## Why it matters here

The user's GI thread treats RC as a candidate for Anoptic's default dynamic GI, and Split RC is the 3D sparse-probe form. The paper leaves many choices open: the history rule, how surrounding probes are weighted, the irradiance normalisation, what happens when the pool runs short, and level-of-detail edges. This repository resolves each one against Chandra's source with file and line references, so an Anoptic Vulkan implementation can start from a known-good list instead of rediscovering it. The WebGPU-forced items carry over to a portable Vulkan or SPIR-V path even where hardware is better. These are 32-bit hash keys, float atomic adds by compare-and-swap, and ray tracing without RT cores. The "build the paper first, then change only with a recorded reason and measurement" rule is also a good process template.

## Key ideas

- **What the paper specifies (their checklist).** N = 4 cascades. Cascade n has spacing Δ₀·2ⁿ, 4ⁿ times the directions and ray length t₀·4ⁿ, with t₀ ≈ 1.6·Δ₀ for 32 base directions on an equal-area direction layout (the paper's footnote says octahedral and Clarberg layouts did worse). Probes are sparse, inserted by visible pixels into a hash table per cascade. Levels of detail double with Chebyshev distance and blend over a 10% overlap. There is one ray per pixel, started on the surface, with R2-sequence directions in runs shared with the parent probe. Shading uses a 6×6 octahedral irradiance map per probe, blended over 8 probes. A second bounce is optional.
- **What the old solver had wrong.** It used a dense 0.5 m grid in a host-set box, 3 cascades, fixed-metre ray lengths, cube-face directions, per-tile random ray directions (the case the paper's Fig. 9 shows failing), a single-parent merge, and six-number shading. It also found a precision bug: positions were passed as 16-bit floats, which step 7.8 mm between 8 and 16 m from the origin, more than the 4 mm ray offset.
- **Forced by WebGPU.** The BVH walk is in a compute shader, with no hardware RT. Hash keys are 32-bit (9 bits per axis, 5 for the level; Chandra uses 64-bit), so a key repeats every 512 cells, and the solver compares the cell before a probe keeps its slot. Float sums are stored as bits in u32 and added by compare-and-swap with retry; this was timed at 0.01 ms of the deposit. A per-probe ray count done the same way took over half the frame, so it became an integer atomic add folded in once per frame. There are no warp shuffles in the merge.
- **Departures, with reasons.** Ray directions use Chandra's line mapping, which fills 76.9% of a last-cascade probe's directions in one frame against 72.8% with the paper's sphere mapping and 61% random. A surface's cell is keyed from a point a quarter-cell in front of the surface. With the second bounce on, this gave 313 and 621 first-cascade probes against 505 and 1,024 without the offset, with the same error band. The cascade for a hit is found by comparing with interval ends rather than by a logarithm. Irradiance is divided by the sum of cosines rather than by Eq. 2's 2π/N, which with 32 directions turns a uniform sky into 0.97–1.06 of itself. History decays at 0.97 per frame and is held at 2 rays or fewer (Chandra's rule; the paper calls its own method "very naive").
- **Reference capture.** Chandra (`entropylost/chandra` at `9af00e8`) was built on Windows with an RTX 3060 Laptop and run for 128 updates on Sponza. The paired WebGPU capture matched its red and cyan emitter labels on all 4,071 emitter pixels. The scripts and hashes are in the repository.
- **Ongoing work (3–7 Dec).** Commits in the window are DDGI atlas tile pools, response to light changes beyond a light's range, H-PLOC staging, and "quiet" timing runs on an RTX 3060 and an Intel GPU.

## Caveats

This is a very young repository (created 10 Nov 2026, 3 stars when fetched) with no paper and no peer review. The audit names its author as "the lead (Mac, Fable 5.2)" at the request of DennisSmolek (the tracking-issue author). It also says the three.js port it compares against "was converted by an agent", so treat its claims as engineering notes to re-check against Chandra. Most measurements are on an Apple M5 Pro or one RTX 3060 and are not performance claims; the tracking issue says a Windows run was still outstanding when phase 1 closed. The relevance to an Anoptic Vulkan RC is my inference.

## Links

- Audit (divergence.md): https://github.com/pmndrs/gi/blob/main/docs/radiance-cascades/divergence.md
- Chandra reference capture notes: https://github.com/pmndrs/gi/blob/main/docs/radiance-cascades/chandra.md
- Refactor plan: https://github.com/pmndrs/gi/blob/main/docs/radiance-cascades/PLAN.md
- Tracking issue #160 (Split RC phase 1): https://github.com/pmndrs/gi/issues/160
- Repository: https://github.com/pmndrs/gi
- Chandra source at the audited commit: https://github.com/entropylost/chandra/tree/9af00e8de135a4126cb137d1ec62b451bd6b8e37
- Split RC paper: https://arxiv.org/abs/2607.20384
