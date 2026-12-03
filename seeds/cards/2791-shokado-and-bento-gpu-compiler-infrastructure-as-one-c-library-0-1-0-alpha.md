---
title: "Shokado and Bento: GPU compiler infrastructure as one C library (0.1.0-alpha)"
authors:
  - "Dale Weiler"
year: 2026
venue: "shokado.org and github.com/shokado/shokado, 0.1.0-alpha released 30 Nov 2026 (author from repository commits; the site names no author)"
arxiv: null
doi: null
source: "https://shokado.org/"
version_reviewed: "web 2026-12-03 (site pages why, uniformity, uber, optimizer, roadmap, bounty; README at main)"
topics:
  - "shader-compilers"
  - "spir-v"
  - "dxil"
  - "structured-ssa"
  - "uniformity-types"
  - "uber-shaders"
  - "single-header-c"
  - "untrusted-input"
seed_rank: 2791
seed_batch: "craft-2026-12-03"
reviewed: "2026-12-03"
pool: "graphics"
relevance_score: 8
lineage: vulkan-realtime-rendering
cites:
  - title: "Shokado: GPU compiler infrastructure"
    url: "https://shokado.org/"
    year: 2026
    arxiv: null
    doi: null
  - title: "shokado/shokado (GitHub repository)"
    url: "https://github.com/shokado/shokado"
    year: 2026
    arxiv: null
    doi: null
  - title: "SPIRV-Tools (spirv-opt, the optimizer Shokado compares itself with)"
    url: "https://github.com/KhronosGroup/SPIRV-Tools"
    year: null
    arxiv: null
    doi: null
see:
  - "1061-uniformity-analysis-in-the-webgpu-shading-language"
  - "1594-beehive-spir-v-toolkit"
---

# Shokado and Bento: GPU compiler infrastructure as one C library (0.1.0-alpha)

## One-sentence takeaway

Shokado is "LLVM for GPU languages" shipped as one dependency-free C library (or an stb-style single header, `bento.h`, via `make unified`). It has a structured-SSA IR, a verifier, a linker, an optimizer, a VM, and its own SPIR-V, DXIL, AIR (`.metallib`) and GLSL writers with no DXC, LLVM or Metal toolchain in the loop. Its language, Bento, puts thread uniformity and uber-shader variants into the type system instead of leaving them to intrinsics and the preprocessor.

## Why it matters here

Anoptic is a C23 Vulkan engine. Today its shader path would mean dragging in glslang/DXC/spirv-opt (large C++ toolchains) or shipping offline SPIR-V. Shokado's pitch is the opposite: a vendorable C library whose memory, files and diagnostics come through host callbacks, which matches the arena-and-callbacks style. Its IR is also meant as a *delivery format*: modules can be linked at run time, left incomplete and patched. That makes "generate shaders from a material graph or from ano at run time" a library call instead of a subprocess. Two ideas are worth stealing even if the library itself is never adopted. The first is the uniformity ladder (`dispatch` > `workgroup` > `simdgroup` > `partgroup` > `thread`), which turns "derivative in divergent code" into a compile error. The second is features with `requires` clauses that compile once into a decision DAG of only the variants actually reachable. Both are relevant to meshlet/task shaders and to radiance-cascade kernels full of subgroup ops. The Anoptic and ano uses are my reading, not claims of the project.

## Key ideas

- **Structured SSA.** Blocks belong to `if` and `loop` instructions rather than a CFG. Every instruction is pure, convergent or impure, and convergent ones (derivatives, barriers) never move across control flow. Passes include inlining, mem2reg "without the dominance frontiers LLVM's mem2reg computes", SROA, if-conversion, CSE, DSE/RLE, a bits pass, DCE and narrowing. Algebraic rewrites live in a table written in a small C-macro DSL (e.g. `~a & ~b` → `~(a | b)` when neither `~` has other uses).
- **Direct back ends.** SPIR-V for Vulkan 1.0–1.4 and OpenGL 4.5, DXIL from SM 6.9 "that passes the validator without DXC", AIR for Metal 3 compute/vertex/fragment written without LLVM, GLSL 4.50/ES 3.10 and a C target. Where a target lacks a feature, it emits polyfills instead of forcing a second code path.
- **Uniformity as types.** Every value carries the widest group it is uniform over. Operations have minimum rungs (quad ops need `quadgroup`, shuffles need `simdgroup`, barriers need their scope, bindless indices need `dispatch` or an explicit non-uniform mark). Requirements are checked through calls, and `thread if` marks intentional divergence.
- **First-class uber shaders.** `feature` blocks hold only `b32`, enums or finite `domain`s, so the variant count is finite. `requires` clauses prune nonsense combinations, guarded bindings exist only in their variants without renumbering, and the bytecode carries a per-entry-point decision DAG. The shader is parsed, checked and optimized once, then instantiated with a struct of feature values.
- **Hostile-input posture.** No source or bytecode should be able to crash, hang or OOM the library. A bug bounty of up to $500 backs this, but only for the official non-alpha release.

## Caveats

This is an alpha with a two-week-old public repository (created 17 Nov 2026). The roadmap lists task and mesh stages, ray tracing, "the rest of DXIL", LICM/SCCP/unrolling and explicit Metal bindless as *later*. So the stages Anoptic cares most about (mesh/task) are not there yet. "Competitive with spirv-opt and with the highest optimization level of DXC" is the project's own claim, and I found no published benchmark. The licence is stated as MIT in `COPYRIGHT` (GitHub's licence detector reports "Other"). I read the site's design pages and the README but did not build it or compile a shader.

## Links

- Site: https://shokado.org/
- Rationale: https://shokado.org/why.html
- Uniformity: https://shokado.org/uniformity.html
- Uber shaders: https://shokado.org/uber.html
- Roadmap: https://shokado.org/roadmap.html
- Repository: https://github.com/shokado/shokado
- Release 0.1.0-alpha: https://github.com/shokado/shokado/releases
