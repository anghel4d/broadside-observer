---
title: "Inferred Shading: GPU-Guided Neural Rendering"
authors:
  - "Mrutunjayya Mrutunjayya"
  - "Selvakumar Panneer"
  - "Carl S. Marshall"
  - "Honnesh Rohmetra"
year: 2026
venue: "arXiv:cs.GR"
arxiv: "2612.25612"
doi: null
source: "https://arxiv.org/abs/2612.25612"
topics:
  - "visibility-buffer"
  - "neural-rendering"
  - "real-time-gi"
  - "rasterization"
seed_rank: 2944
seed_batch: "craft-2026-12-23"
reviewed: "2026-12-23"
pool: "graphics"
relevance_score: 8
lineage: neural-rendering
cites: []
see: []
---

# Inferred Shading: GPU-Guided Neural Rendering

## One-sentence takeaway

Rasterize a visibility buffer (object and primitive IDs) with fixed-function hardware, then let a fixed-cost network infer texturing and dynamic lighting that approximates a ray-traced reference; the authors report over 200x speedup versus traditional ray tracing.

## Why it matters here

Anoptic already leans toward a visibility-buffer / ID-driven pipeline; this is a concrete data point on using that same G-buffer-free ID input as the conditioning signal for learned shading, with a constant per-frame cost — attractive for an RTS camera where frame budget must stay flat as unit counts climb.

## Key ideas

- Input is the GPU's own rasterized visibility buffer: object IDs and primitive IDs, not hand-authored textures.
- A network performs both scene texturing and lighting at fixed compute cost, taking lighting and camera parameters as input to produce novel views and relighting.
- Authoring workflow migrates scenes from content tools into an interactive engine and simplifies training-data acquisition (ray-traced targets).
- Reported: complex shading effects inferred with >200x performance improvement over a traditional ray-tracing approach.

## Caveats

- Per-scene learned appearance: the abstract implies training against a given scene; generalization to procedurally changing RTS maps is not established.
- 200x is versus ray tracing, not versus a tuned raster + probe GI pipeline like radiance cascades.
- Reviewed from the arXiv abstract only; network size, resolution and hardware not checked.

## Links

- arXiv: [2612.25612](https://arxiv.org/abs/2612.25612)
- PDF: https://arxiv.org/pdf/2612.25612
