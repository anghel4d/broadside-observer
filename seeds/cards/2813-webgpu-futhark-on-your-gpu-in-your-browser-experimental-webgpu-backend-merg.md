---
title: "WebGPU - Futhark on your GPU in your browser (experimental WebGPU backend merged)"
authors:
  - "Troels Henriksen"
year: 2026
venue: "Futhark blog (futhark-lang.org), 4 Dec 2026; diku-dk/futhark PR #2140 (Sebastian Paarmann), merged 3 Dec 2026"
arxiv: null
doi: null
source: "https://futhark-lang.org/blog/2026-12-04-webgpu.html"
version_reviewed: "web 2026-12-04 (fetched 2026-12-05)"
topics:
  - "array-languages"
  - "futhark"
  - "webgpu"
  - "wgsl"
  - "gpu-code-generation"
  - "pointer-free-shaders"
  - "uniform-control-flow"
seed_rank: 2813
seed_batch: "craft-2026-12-05"
reviewed: "2026-12-05"
pool: "languages"
relevance_score: 7
lineage: array-languages
cites:
  - title: "Futhark: Purely Functional GPU-Programming with Nested Parallelism and In-Place Array Updates"
    url: "https://doi.org/10.1145/3062341.3062354"
    year: 2017
    arxiv: null
    doi: "10.1145/3062341.3062354"
  - title: "A WebGPU backend for Futhark (MSc thesis, Sebastian Paarmann)"
    url: "https://futhark-lang.org/student-projects/sebastian-msc-thesis.pdf"
    year: 2024
    arxiv: null
    doi: null
  - title: "Pushing the Boulder: Addressing key limitations of the Futhark WebGPU backend (BSc thesis, Caleb Andreasen)"
    url: "https://futhark-lang.org/student-projects/caleb-bsc-thesis.pdf"
    year: null
    arxiv: null
    doi: null
  - title: "WebGPU Shading Language (W3C)"
    url: "https://www.w3.org/TR/WGSL/"
    year: null
    arxiv: null
    doi: null
see:
  - "1002-futhark-purely-functional-gpu-programming"
  - "1061-uniformity-analysis-in-the-webgpu-shading-language"
  - "2791-shokado-and-bento-gpu-compiler-infrastructure-as-one-c-library-0-1-0-alpha"
---

# WebGPU - Futhark on your GPU in your browser (experimental WebGPU backend merged)

## One-sentence takeaway

Futhark merged an experimental WebGPU backend (PR #2140, the result of an MSc thesis in 2024, a BSc thesis the following year, and Henriksen's own work this year). The post is an unusually honest field report on what breaks when a data-parallel array-language compiler targets WGSL. WGSL has no f64 and no native 64-bit integers, so 64-bit atomics fail. There is no `goto`, so GPU bounds checks are silently dropped. The biggest problem is that WGSL has no pointer assignment, so any flow-variant array (`let C = if c then A else B`, many loops) can make a program uncompilable. Storage-buffer bindings are capped at roughly 10–20 per shader, and fences are allowed only in uniform control flow, which quietly breaks spinlock-based histograms.

## Why it matters here

ano wants a GPU path for columnar kernels, and Anoptic generates Vulkan shaders. Futhark's list is a ready-made checklist of where a high-level array IR collides with shader-language restrictions. (1) **Memory blocks as values.** Futhark's imperative IR assigns memory pointers (`SetMem`). With no pointer assignment, the two fixes on the table are copying into a preallocated block, or statically bounding the set of possible blocks and turning each index into a conditional. ano's lowering should decide up front which of the two it uses. In my reading, SPIR-V's logical addressing has a similar restriction on selecting pointers unless the variable-pointers capabilities are enabled, so this is not only a browser problem. (2) **Fusion versus binding limits.** Hoisting, fusion and flattening make it hard to predict how many buffers a shader binds, which argues for bindless or descriptor-heap designs on the Vulkan side. (3) **Fences and uniformity.** The fence rule is the same uniformity discipline as card 1061 and Shokado's uniformity ladder (2791), and Futhark's spinlock histograms are a concrete casualty. (4) **Testing.** Node.js plus a CPU WebGPU implementation (Lavapipe) gives GPU-free CI, but the actual browser and GPU are not tested.

## Key ideas

- **Architecture.** The backend generates C that calls the WebGPU API and compiles it with Emscripten (Asyncify bridges the synchronous C calls and the asynchronous browser). WGSL kernels are embedded as strings, produced by a new code generator built on a Haskell WGSL library (`language-wgsl`). The JavaScript API is the same as the `wasm` and `multicore` backends.
- **Easy limits.** No f64 (avoid it). f16 was at first always required, which broke Firefox; it is now conditional ("this is no longer an issue"). i64/u64 are emulated with 32-bit arithmetic, but 64-bit atomics cannot be, so 64-bit histograms fail, including ones the compiler introduces internally.
- **Hard limits.** Pointer assignment, as above. Functions with pointer parameters need `unrestricted_pointer_parameters`, which Firefox does not implement, and the prepended runtime code also uses them. Fences are only legal in uniform control flow, so the generator currently ignores them, knowingly producing wrong results for complicated tuple-typed histograms.
- **Status.** Mandelbrot and N-body examples run in Chromium. A separate `futhark-webgpu` examples repository exists. Remaining limits are documented in the `futhark webgpu` manpage. Nothing has been benchmarked, and the backend uses the same optimization pipeline as the CUDA/OpenCL backends.
- **Why merge now.** "The WebGPU backend serves no-one by staying unmerged for another year." Henriksen expects WebGPU will eventually need backend-specific optimization choices.

## Caveats

This is an experimental backend, explicitly described as "fragile". There are no performance numbers, and GPU CI does not cover WebGPU. Several fixes are proposals, not implementations. The parallels to SPIR-V and Vulkan, and to ano's lowering, are my inference; the post is about WGSL and browsers. It is a maintainer's blog post, not a paper.

## Links

- Post: https://futhark-lang.org/blog/2026-12-04-webgpu.html
- Merged PR #2140 (Add WebGPU backend): https://github.com/diku-dk/futhark/pull/2140
- WebGPU examples repository: https://github.com/diku-dk/futhark-webgpu
- N-body example: https://futhark-lang.org/examples/webgpu/nbody.html
- MSc thesis (Paarmann, 2024): https://futhark-lang.org/student-projects/sebastian-msc-thesis.pdf
- BSc thesis (Andreasen): https://futhark-lang.org/student-projects/caleb-bsc-thesis.pdf
- language-wgsl (Haskell): https://hackage.haskell.org/package/language-wgsl-0.1.0.0
