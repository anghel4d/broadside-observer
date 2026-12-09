---
title: "D3D12 Work Lists: GPU-Driven Rendering with Dynamic Program Selection (spec v0.86)"
authors:
  - "Microsoft Direct3D team (DirectX-Specs)"
year: 2026
venue: "Microsoft DirectX-Specs, d3d/WorkLists.md, v0.86 dated 4 Dec 2026 (first published 21 Aug 2026 Toronto time; implementations not yet available, preview hoped for in 2027); linked from Graphics Programming Weekly 466 (6 Dec 2026)"
arxiv: null
doi: null
source: "https://microsoft.github.io/DirectX-Specs/d3d/WorkLists.html"
version_reviewed: "web, v0.86 (12/4/2026) as fetched 2026-12-09"
topics:
  - "gpu-driven-rendering"
  - "indirect-dispatch"
  - "pipeline-selection"
  - "d3d12"
  - "graphics-api-design"
  - "gpu-culling"
  - "render-graph"
seed_rank: 2839
seed_batch: "craft-2026-12-09"
reviewed: "2026-12-09"
pool: "graphics"
relevance_score: 8
lineage: gpu-driven-rendering
cites:
  - title: "D3D12 Indirect Drawing (ExecuteIndirect) specification"
    url: "https://microsoft.github.io/DirectX-Specs/d3d/IndirectDrawing.html"
    year: 2015
    arxiv: null
    doi: null
  - title: "D3D12 Work Graphs specification"
    url: "https://microsoft.github.io/DirectX-Specs/d3d/WorkGraphs.html"
    year: 2024
    arxiv: null
    doi: null
---

# D3D12 Work Lists: GPU-Driven Rendering with Dynamic Program Selection (spec v0.86)

## One-sentence takeaway

Work Lists is a public, pre-implementation D3D12 spec that fixes the main hole in ExecuteIndirect. The GPU reads a per-record index into an app-owned, GPU-resident *program table* and so picks a different PSO for each draw, mesh dispatch, compute dispatch or DispatchRays inside one `DispatchList` call. Each PSO keeps its own indirect-argument layout, and shared bindings live once per batch instead of in every record. At Tier 2, lists chain on the GPU (`NextDispatchList`), so a whole cull → compute → draw → raytrace pipeline can run behind one CPU call.

## Why it matters here

Anoptic's renderer is GPU-driven (culling, meshlets, a visibility buffer). The awkward part is always material/PSO bucketing. Today you either read counts back to the CPU or issue one indirect call per possible PSO with zero counts, which the spec says can "overwhelm implementations with empty calls". This spec is the clearest written statement of what a portable answer looks like: program identifiers in a GPU table, per-PSO argument signatures compiled into the state object so drivers can specialise the unpack, primary/secondary record fan-out, and explicit rules for ordering and state leakage. Even before any driver ships it, it is a design checklist for Anoptic's own indirect layer and render-graph IR: which bindings vary per draw versus per batch, how records are padded, when a producer list must wait before its consumer reads, and what state is reset at the end. My note, not the spec's: Vulkan's `VK_EXT_device_generated_commands` (indirect execution sets) is the closest cross-API analogue, so an abstraction designed against both is a reasonable goal.

## Key ideas

- **Motivation (verbatim problem).** ExecuteIndirect cannot change PSOs. Selecting among many PSOs on the GPU timeline means one call per possible PSO with a zero count for inactive ones. Work Lists replaces that with a per-record `ProgramTableIndex` into a table of 32-byte `D3D12_PROGRAM_IDENTIFIER`s (the same identifier type used by Work Graphs and raytracing). Any producer can write the table: CPU upload, copy, or shader UAV writes.
- **Two-level signatures.** An `ID3D12ProgramCommandSignature` is the per-PSO argument layout, associated with the program at state-object creation, and is the unit of compile-time hardware specialisation. An `ID3D12WorkListSignature` is the per-list container that wraps one or more of them under a shared global root signature. Executable classes are fixed by the dispatch-trigger argument: graphics (`_DRAW`, `_DRAW_INDEXED`, `_DISPATCH_MESH`), compute (`_DISPATCH`, `_FIXED_DISPATCH`) or raytracing (`_DISPATCH_RAYS_DIMENSIONS`).
- **Per-binding source.** Each argument declares whether it comes from the primary record (shared by a batch, e.g. vertex/index buffer views or a per-material CBV) or from secondary records (one per execution, e.g. instance counts or a per-draw root SRV). Per-program local root arguments can sit in the program-table slot, as in raytracing shader records. Records are padded to natural per-argument alignment, unlike ExecuteIndirect's tightly packed records.
- **GPU-resident work description.** Record counts, records, program-table contents and the dispatch-input header all live in GPU memory. The CPU call only gives the header address and upper bounds (e.g. `MaxPrimaryRecords`). The worked example is a frustum-culling compute shader that emits per-program secondary lists, builds the primary list and fills the dispatch input for a Tier 1 `DispatchList`.
- **Tier 2: continuations and signature arrays.** Each list may publish `NextDispatchList`, and a null pointer stops the chain. An `ID3D12WorkListSignatureArray` lets each list in a chain pick its own signature and so switch class (compute → graphics → raytracing). A list whose shaders write the next list's input must set `_END_WITH_WAIT_FOR_COMPLETION`; otherwise the next list may launch before this one retires. Render targets, viewport, scissor and depth-stencil state stay fixed across the whole chain.
- **Ordering, state and debugging.** Graphics records execute in array order unless `_ALLOW_OUT_OF_ORDER_GRAPHICS` is set. Compute and raytracing records have no order. Bindings touched by any signature in the chain are reset once, at the end of the whole call; nothing is reset between lists. Every tier includes progress markers and timestamps per execution, batch or list. Tier 2 adds GPU-timeline validation hooks, because the CPU can only validate the head list.

## Caveats

This is a specification, not a shipped feature. The spec itself says implementations are not ready and hopes for a preview "some time in 2027", and it has changed shape repeatedly since v0.1 (April 2025; tiers removed in v0.3, re-added later, signatures split in v0.76). Open issues include which extra graphics state records may set (topology, stencil ref, shading rate; render targets, scissors and viewports are "expected to be hard") and portability of graphics/compute programs. No performance data exists. Everything here is D3D12-specific, and the Vulkan comparison above is my own, not the spec's.

## Links

- Spec (HTML): https://microsoft.github.io/DirectX-Specs/d3d/WorkLists.html
- Spec source and history: https://github.com/microsoft/DirectX-Specs/blob/master/d3d/WorkLists.md
- ExecuteIndirect spec (for comparison): https://microsoft.github.io/DirectX-Specs/d3d/IndirectDrawing.html
- Graphics Programming Weekly 466 (where it surfaced): https://www.jendrikillner.com/post/graphics-programming-weekly-issue-466/
