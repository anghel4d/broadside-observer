---
title: "VK_EXT_cooperative_vector (Vulkan 1.4.370): cross-vendor per-invocation matrix-vector ops for small neural networks in shaders"
authors:
  - "Jeff Bolz"
  - "Matthew Netsch"
  - "Vikram Tarikere"
  - "Alan Baker"
  - "Russell Liu"
  - "Alexander Galazin"
  - "Tobias Hector"
year: 2026
venue: "Khronos Vulkan specification 1.4.370 (4 Dec 2026): extension appendix and proposal document, revision 1 dated 2026-11-30"
arxiv: null
doi: null
source: "https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.370/proposals/VK_EXT_cooperative_vector.adoc"
version_reviewed: "Vulkan-Docs tag v1.4.370 (proposal revision 1, 2026-11-30)"
topics:
  - "vulkan"
  - "spir-v"
  - "cooperative-vector"
  - "neural-shading"
  - "tensor-cores"
  - "small-mlp-inference"
  - "robust-buffer-access"
seed_rank: 2814
seed_batch: "craft-2026-12-05"
reviewed: "2026-12-05"
pool: "graphics"
relevance_score: 7
lineage: vulkan-realtime-rendering
cites:
  - title: "VK_EXT_cooperative_vector proposal (Vulkan-Docs v1.4.370)"
    url: "https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.370/proposals/VK_EXT_cooperative_vector.adoc"
    year: 2026
    arxiv: null
    doi: null
  - title: "VK_EXT_cooperative_vector extension appendix (Vulkan-Docs v1.4.370)"
    url: "https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.370/appendices/VK_EXT_cooperative_vector.adoc"
    year: 2026
    arxiv: null
    doi: null
  - title: "Real-time Neural Radiance Caching for Path Tracing"
    url: "https://arxiv.org/abs/2106.12372"
    year: 2021
    arxiv: "2106.12372"
    doi: "10.1145/3450626.3459812"
see:
  - "1378-real-time-neural-radiance-caching-for-path-tracing"
  - "2253-neural-caching-of-prefiltered-radiance-for-specular-lighting"
  - "2812-flashm2l-a-parity-ordered-fp64-tensor-core-multipole-to-local-operator-that"
---

# VK_EXT_cooperative_vector (Vulkan 1.4.370): cross-vendor per-invocation matrix-vector ops for small neural networks in shaders

## One-sentence takeaway

Vulkan 1.4.370 (4 Dec 2026) ratifies `VK_EXT_cooperative_vector`, with contributors from NVIDIA, Qualcomm, Imagination, Google and AMD. It promotes the compatible API parts of `VK_NV_cooperative_vector` to a multi-vendor extension. Each shader invocation can do a matrix-vector multiply(-add) and outer-product accumulation on *ordinary* SPIR-V vectors, using dedicated matrix hardware, without the full-subgroup, uniform-control-flow model of cooperative matrices. Loading a matrix is split from multiplying, and taking an outer product is split from accumulating it, to match `dx::linalg`.

## Why it matters here

Small per-pixel or per-probe MLPs (neural radiance caching, card 1378; neural prefiltered radiance, card 2253; neural texture or material decoders) used to be an NVIDIA-only path in Vulkan. With an EXT backed by AMD, Qualcomm, Imagination and Google, an Anoptic renderer can plan for such networks as a portable option rather than a vendor branch, once drivers ship. The cooperative-vector model fits *divergent* shader code. Vectors and matrices are logically owned by each invocation, and the hardware may cooperate behind the scenes. That suits per-probe evaluation in a radiance-cascade merge or a per-hit cache query, where uniform subgroups cannot be assumed. The optional `cooperativeVectorTraining` capability (outer product plus accumulate) also covers online training of the kind NRC does. Pairs with card 2812: low-precision matrix units are where an M2L-style GI operator would want to run. These uses are my reading; the extension itself is technique-agnostic.

## Key ideas

- **Types.** Plain SPIR-V vectors (long vectors with `SPV_EXT_long_vector`), plus an abstract matrix type (`OpTypeCooperativeVectorMatrixEXT`) that carries component interpretation, dimensions and use. Layout and transpose are constant operands of the load, so the type is independent of memory layout. The size limit is `maxCooperativeVectorComponents`.
- **Queries and conversion.** `vkGetPhysicalDeviceCooperativeVectorPropertiesEXT` enumerates the supported (input, input interpretation, matrix, bias, result, transpose) combinations, and every multiply must match one of them. `vkConvertCooperativeVectorMatrixEXT` and `vkCmdConvertCooperativeVectorMatrixEXT` convert to and from an optimal opaque layout. NV names of identical definitions become aliases, but the feature structs and SPIR-V capabilities stay distinct.
- **Robustness.** `cooperativeVectorRobustBufferAccess` must be supported when the extension is advertised but can be left disabled. Matrix loads may read whole aligned 4-byte blocks, and descriptor ranges may round up to multiples of 4. Physical-storage-buffer accesses are never made robust.
- **Semantic change from NV.** In GLSL, `matrixElement` is an array index and strides are counted in elements; NV used byte offsets and byte strides. The proposal's GLSL example loads a 32×6 fp16 matrix with `coopVecMatrixLoadEXT` and runs `coopVecMatMulAddEXT` with a bias vector.
- **Same release.** `VK_EXT_shader_early_and_late_fragment_tests` (building on AMD's earlier extension) adds an `EarlyAndLateFragmentTestsEXT` SPIR-V execution mode "so occluded fragments are able to be discarded without being shaded" (Phoronix). Worth a look for depth-heavy meshlet passes; I have not read its spec text.

## Caveats

This is a ratified specification, not a shipped capability. I checked no driver support, and supported type combinations and performance will vary by vendor. The proposal names no benchmark and no particular technique. Moving off the NV extension requires code changes (element-indexed strides, new feature struct). Whether neural shading belongs in Anoptic's renderer at all is a design decision this card does not settle. The early-and-late fragment tests note is from Phoronix and the 1.4.370 changelog only.

## Links

- Proposal document: https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.370/proposals/VK_EXT_cooperative_vector.adoc
- Extension appendix (contributors, issues): https://github.com/KhronosGroup/Vulkan-Docs/blob/v1.4.370/appendices/VK_EXT_cooperative_vector.adoc
- Vulkan-Docs v1.4.370 release: https://github.com/KhronosGroup/Vulkan-Docs/releases/tag/v1.4.370
- Phoronix summary of 1.4.370: https://www.phoronix.com/news/Vulkan-1.4.370
