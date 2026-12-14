---
title: "KCert: A Verified Optimizing Compiler for GPU Kernels"
authors:
  - "Aananth Venkatesh"
  - "Saurabh Agarwal"
  - "Yoga Sri Varshan Varadharajan"
  - "Aditya Akella"
year: 2026
venue: "arXiv preprint, cs.PL, v1 (PDF stamp 11 Dec 2026; first announced in the Mon 14 Dec 2026 listing); University of Texas at Austin"
arxiv: "2612.18795"
doi: null
source: "https://arxiv.org/abs/2612.18795"
version_reviewed: "arXiv v1 PDF read 2026-12-14: abstract, 1 (introduction, three enabling ideas, implementation and results summary), 2.3 (verifying optimizations instead of kernels), the ownership-certificate and trusted-computing-base paragraphs of 3, 4.2 (agent-extended pass library and the bootstrap loop), the pass-library table, 5.3 (AccelOpt and CudaForge over KCert pass schedules, hidden correctness checks) and the 5.x case study of adding a pass. The Rocq model details, the per-operator error-amplification proofs, the full KernelBench tables and the related-work section were skimmed, not traced"
topics:
  - "gpu-kernels"
  - "verified-compilation"
  - "agent-harness-runtime"
  - "autoresearch-experiment-selection"
  - "agent-failure-localization"
  - "mlir"
  - "floating-point-error-bounds"
seed_rank: 2882
seed_batch: "frontier-2026-12-14"
reviewed: "2026-12-14"
pool: "languages"
relevance_score: 9
lineage: agent-harness-runtime
cites:
  - title: "KernelBench: Can LLMs Write Efficient GPU Kernels?"
    url: "https://arxiv.org/abs/2502.10517"
    year: 2025
    arxiv: "2502.10517"
    doi: null
  - title: "Formal verification of a realistic compiler"
    url: "https://doi.org/10.1145/1538788.1538814"
    year: 2009
    arxiv: null
    doi: "10.1145/1538788.1538814"
  - title: "MLIR: Scaling Compiler Infrastructure for Domain Specific Computation"
    url: "https://doi.org/10.1109/CGO51591.2021.9370308"
    year: 2021
    arxiv: "2002.11054"
    doi: "10.1109/CGO51591.2021.9370308"
  - title: "Towards Robust Agentic CUDA Kernel Benchmarking, Verification, and Optimization"
    url: "https://arxiv.org/abs/2509.14279"
    year: 2025
    arxiv: "2509.14279"
    doi: null
  - title: "AccelOpt: A Self-Improving LLM Agentic System for AI Accelerator Kernel Optimization"
    url: "https://arxiv.org/abs/2511.15915"
    year: 2025
    arxiv: "2511.15915"
    doi: null
  - title: "CudaForge: An Agent Framework with Hardware Feedback for CUDA Kernel Optimization"
    url: "https://arxiv.org/abs/2511.01884"
    year: 2025
    arxiv: "2511.01884"
    doi: null
  - title: "Kevin: Multi-Turn RL for Generating CUDA Kernels"
    url: "https://arxiv.org/abs/2507.11948"
    year: 2025
    arxiv: "2507.11948"
    doi: null
see:
  - "2864-a-fast-kernel-is-not-a-ship-field-lessons-from-agentic-optimization-in-vllm"
  - "1021-a-contract-grade-verifier-for-llm-generated-gpu-kernels"
  - "2635-compcert4lean-porting-a-verified-c-compiler-to-lean-in-six-weeks-with-pa"
  - "1020-vero-can-ai-agents-build-formally-verified-software-repositories"
---

# KCert: A Verified Optimizing Compiler for GPU Kernels

## One-sentence takeaway

Stop asking agents to write CUDA and then testing it: give them a library of MLIR-to-MLIR GPU passes, each proved once in Rocq to keep memory safety, race and deadlock freedom, termination and bit-exact results (or a proved error bound) for every input the kernel's contract admits, and let them search over pass schedules; checking a proposal takes milliseconds without compiling or running anything, and 96 passes reach geometric-mean speedups of up to 2.10× over PyTorch Eager and 1.42× over torch.compile on KernelBench.

## Why it matters here

This is the "is the kernel right" answer to the agent-loop problem that 2864 (AMMO in vLLM) describes from the field and that 1021 attacks with a stronger post-hoc verifier. The design move is to make the search space correct by construction instead of filtering bad outputs afterwards. Agents can still extend the space, but only by submitting a pass plus a proof against a locked specification. For Broadside agent loops that touch Anoptic GPU code or ano's GPU lowering, that suggests a shape: a small verified rewrite vocabulary over a plain reference kernel, schedules as the agent's output, and the profiler deciding which schedule wins. The CudaForge/AccelOpt result says it also costs fewer tokens than generating raw CUDA. The ano and Anoptic readings are this card's, not the paper's. The paper targets ML kernels on NVIDIA Ampere and Hopper.

## Key ideas

- **Verify transformations, not kernels.** The input is a sequential reference kernel in structured MLIR, a contract describing valid inputs, a numerical error policy and a target GPU. An untrusted search agent proposes passes and parameters. Each pass is a rewrite plus a validator, and the Rocq proof covers every kernel the validator accepts. Guarantees compose across passes back to the reference, for all problem sizes, unlike equivalence checkers that fix sizes (VOLTA: 11 s for a 32×32×32 tile, 440 s for 64×64×32). Validation is about 3 ms for matmuls from 32³ to 4096³.
- **Ownership certificates keep proofs local.** Only passes that change the threading model re-prove race freedom and barrier alignment. They then attach an ownership certificate, so later local rewrites are proved per thread and per owned slice. Cooperative patterns such as matmul data movement live in reusable verified templates, proved one output tile at a time.
- **Error bounds compose.** Local rounding error and downstream amplification are bounded separately, with amplification bounds proved for eleven operator families. Tensor Core and fast-math behaviour enter as explicit, GPU-tested assumptions. Those tests found two fast-math instructions whose error exceeds NVIDIA's documented bounds, and that TF32 Tensor Cores flush small subnormal inputs to zero.
- **Agents grow the compiler.** When search plateaus, the search agent prototypes a rewrite, times it, and asks a separate compiler agent to write the pass, validator and proof. The core specification is locked during this step, so a Rocq-checked pass needs no human review. In one case (KernelBench L2 task 13) Claude Opus 5.5 in Claude Code added a reduction-commutes-with-convolution pass in 1 h 16 min (3,409 verified lines), taking the kernel from 10.49× to 16.68×. 90 of 91 Ampere passes carried over to Hopper unchanged.
- **Search over schedules beats search over CUDA.** AccelOpt and CudaForge (Claude Sonnet 5.5) were adapted to emit KCert pass sequences on 25 KernelBench tasks. All 25 passed hidden correctness checks (shifted inputs, reward-hack probes), against 4/25 and 3/25 raw-CUDA failures that had passed the visible tests. LLM API cost fell 30–41% and search ran 1.8–2.4× faster, with speedups within 7% and 1% of the CUDA arms. On five quantized LLM inference formats, KCert beat hand-tuned kernels by 1.05–1.30×.

## Caveats

The trusted base is large: the MLIR printer and parser, Rocq checker and extraction, OCaml, mlir-opt, LLVM, ptxas, the CUDA driver, the hardware, and the reference kernel plus contract. The GPU model is validated by conformance and litmus tests, not proved against silicon. Performance is bounded by what the pass library can express; the one gap the paper shows (20.58× for raw CUDA vs 10.49× before the new pass) needed a new proof. Evaluation is KernelBench-centred on two NVIDIA generations, and the agent-search comparison is 25 tasks with one run per task. The proofs were largely written by AI agents against a human-written model and specification. No code URL is given in the paper.

## Links

- arXiv: https://arxiv.org/abs/2612.18795
- PDF: https://arxiv.org/pdf/2612.18795
