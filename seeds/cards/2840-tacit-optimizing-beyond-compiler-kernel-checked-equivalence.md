---
title: "Optimizing beyond the compiler with kernel-checked equivalence proofs (Tacit Research)"
authors:
  - "Tacit Research"
year: 2026
venue: "Tacit Research blog, 4 Dec 2026"
arxiv: null
doi: null
source: "https://tacitresearch.com/blog/proved-faster-machine-code/"
version_reviewed: "web, as fetched 2026-12-09"
topics:
  - "translation-validation"
  - "binary-rewriting"
  - "lean4"
  - "arm64"
  - "superoptimization"
  - "constant-time"
  - "llm-agents"
  - "simulation-proofs"
seed_rank: 2840
seed_batch: "craft-2026-12-09"
reviewed: "2026-12-09"
pool: "languages"
relevance_score: 8
lineage: type-safety
cites:
  - title: "AlphaEvolve: A coding agent for scientific and algorithmic discovery"
    url: "https://arxiv.org/abs/2506.13131"
    year: 2025
    arxiv: "2506.13131"
    doi: null
  - title: "SuperCoder: Assembly Program Superoptimization with Large Language Models"
    url: "https://arxiv.org/abs/2505.11480"
    year: 2025
    arxiv: "2505.11480"
    doi: null
  - title: "Formal Verification of Signal (Google DeepMind)"
    url: "https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf"
    year: 2026
    arxiv: null
    doi: null
see:
  - "1231-alphaevolve-a-coding-agent-for-scientific-and-algorithmic-disc"
---

# Optimizing beyond the compiler with kernel-checked equivalence proofs (Tacit Research)

## One-sentence takeaway

An agent rewrites the hottest functions of a *compiled* Arm64 binary and must prove in Lean, against a model of Arm64 instruction semantics, that each patched function is equivalent to the original. Every call the original returns from must return the same caller-visible state, leave memory the same and make the same system calls. A kernel-checked acceptance pipeline then admits the byte patch only for the exact build it was proved against. On AWS Graviton4 this made unzip 1.61×, ICU's UTF-8→UTF-16 conversion 1.28× and libsignal 1.13× faster end to end (1.33× on average), and the s2n-bignum routines improved 1.04–1.34×, with constant-time proofs for code that handles secrets.

## Why it matters here

This is translation validation done per function, after the compiler, with a fixed theorem shape that needs no specification of what the function is *for*. That is the right shape for Anoptic's hot loops and ano's backend. We never have to prove what a SIMD kernel computes, only that a hand- or agent-tuned version matches the reference the compiler produced. The ICU example is exactly the aliasing pessimisation that hurts our buffer code: the compiler reloads an output pointer from the stack after every byte store because it cannot rule out the store clobbering it. The rewrite keeps the pointer in a register, checks the stack copy off the critical path, and on a mismatch jumps back into the original code. The proof architecture is reusable: one fixed equivalence statement, simulation at entry/call/return/loop heads, loop invariants as the relation at loop heads, and a one-time composition lemma. It is the binary-level counterpart of the Lean-level verified-optimisation work in the library (2410), and it is a concrete answer to "how do we trust agent-written fast paths?"

## Key ideas

- **Fixed statement, no spec.** ∀s. s ⇓_O t1 ⇒ ∃t2. s ⇓_R t2 ∧ t1 ≈ t2, over every machine state. ≈ compares caller-visible state: result and callee-saved registers, the stack pointer, memory outside scratch space, and the syscall record. Calls to other code are black boxes that follow the calling convention, so the rewrite must make the same calls in the same order.
- **Acceptance pipeline.** Lean's kernel rechecks the proof against the exact rewrite bytes. A second check confirms the patch writes only those bytes. Byte checks confirm that return-address signing, branch landing pads and stack protection are kept. For secret-handling code, a checker that is itself proved in Lean rejects branches on secrets and secret-dependent addresses. A loader patches at startup only after confirming the build matches, and the source is untouched.
- **Proof method.** For functions that make calls (ICU's encoder), the agent proves a step-by-step *simulation*: matching points at entry, each call, return and each loop head, with library lemmas discharging the stretches where both sides run identical instructions. For call-free routines (crypto), it states pre/postconditions and proves that both versions meet them. A wrong description can only leave a proof unfinished, never yield a false result.
- **Rewrites found.** unzip's CRC loop goes from 43 to 5 instructions with `crc32x`, guarded by checking each of the 256 entries of the writable table on first use. ICU keeps the pointer in a register with a fallback jump. libsignal keeps all field limbs in registers and doubles operands in squaring. s2n-bignum swaps Karatsuba for schoolbook, which is faster on Graviton4.
- **Measurement hygiene.** The baseline is the best of several compiler/flag builds. Inputs differ from the ones the agent saw. Each version runs 11 times alternating with an original-vs-original control, and a gain counts only if it beats the control by twice the run-to-run spread. All six attempted program functions got accepted rewrites; four were faster.

## Caveats

This is a company blog post, not a peer-reviewed paper; the code and proofs are not public, and I did not check them. The Arm64 model covers a single thread in user mode. Signals and exceptions are handled by checks, and the stack rule for signal handlers is "argued, not proved". There is one function at a time: no inlining or merging of calls, no reading ahead of the original's memory accesses (so no typical vectorised loops), no jump tables or recursion. The constant-time checker excludes vector instructions and ignores speculation. Arm64 Linux only, timed on one CPU. AWS's hand-tuned `_alt` s2n-bignum routines still beat the agent on 8 of 10. The trusted base explicitly includes the Lean kernel, the Arm64 model, the fixed statement, the byte checks, the loader and the processor.

## Links

- Blog post (HTML): https://tacitresearch.com/blog/proved-faster-machine-code/
- Arm64 model lineage, DeepMind Signal verification (PDF): https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf
- SuperCoder (cited baseline idea): https://arxiv.org/abs/2505.11480
- AlphaEvolve (cited): https://arxiv.org/abs/2506.13131
