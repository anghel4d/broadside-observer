---
title: "Proof-producing Derivation of a Modern Regular Expression Matcher in Rocq"
authors:
  - "Kacper F. Korban"
  - "Aurèle Barrière"
  - "Clément Pit-Claudel"
year: 2026
venue: "arXiv:2612.28652 [cs.PL], December 2026"
arxiv: "2612.28652"
doi: null
source: "https://arxiv.org/abs/2612.28652"
version_reviewed: "arXiv:2612.28652v1 (17 Dec 2026), full PDF read"
topics:
  - "regular-expressions"
  - "pikevm"
  - "formal-verification"
  - "rocq"
  - "compcert"
  - "relational-compilation"
  - "systems-craft"
seed_rank: 2920
seed_batch: "craft-2026-12-19"
reviewed: "2026-12-19"
pool: "languages"
relevance_score: 8
lineage: text-layout
cites:
  - title: "Linear-time regular expression matching in V8 (non-backtracking experimental engine)"
    url: "https://v8.dev/blog/non-backtracking-regexp"
    year: 2021
    arxiv: null
    doi: null
  - title: "Rupicola: Relational Compilation for Performance-Critical Applications"
    url: "https://dl.acm.org/doi/10.1145/3519939.3523707"
    year: 2022
    arxiv: null
    doi: "10.1145/3519939.3523707"
see:
  - "2604-regular-expression-derivatives-re-examined"
  - "2488-structural-regular-expressions"
  - "2635-compcert4lean-porting-a-verified-c-compiler-to-lean-in-six-weeks-with-pa"
---

# Proof-producing Derivation of a Modern Regular Expression Matcher in Rocq

## One-sentence takeaway

Korban, Barrière, and Pit-Claudel derive a verified, pointer-free C implementation of a linear-time PikeVM regex matcher from a high-level Rocq model (Warblre ECMAScript semantics to CompCert Clight) using relational compilation, invariant transfer, and contract-templated runtime components—beating V8's unverified `/l` PikeVM by ~20% on average and matching the Rust `regex` crate's PikeVM on a quarter to half of rebar benchmarks.

## Why it matters here

For `ano` text/pattern tooling and Anoptic's string/rule layers, the real craft prize here is not just a verified regex engine—it is the lowering recipe for turning a clean reference interpreter into fast, host-embeddable C without giving up invariants. Four engineering patterns are directly stealable: (1) replacing an O(|bytecode|) boolean seen-set reset with an O(1) generation-counter array whose overflow freedom is proved once on the high-level model; (2) keeping compiled bytecode and auxiliary tables strictly position-independent (zero internal pointers) so a moving GC or arena relocation needs no pointer fixups; (3) compiling templated component slots (string representation, allocator, seen-set, SIMD prefix search) against small contracts so the same core runs zero-copy over both 8-bit Latin-1 and 16-bit UTF-16 host strings; and (4) exploiting bytecode-layout invariants (one fork target is always `pc + 1`) during lowering to shrink instruction encodings.

## Key ideas

- **Two-stage certifying pipeline (Gallina → PIR → Clight).** Starting from Linden's verified PikeVM model (which already connects to the Warblre ECMAScript regex specification), the authors manually flatten control flow into a shallowly embedded EDSL, reify it via proof-producing relational compilation into a small register/loop IR (`PIR`), and lower `PIR` to CompCert `Clight` with a verified compiler.
- **High-level invariant transfer to bounded data structures.** Properties proved on the abstract model travel through relational compilation to justify low-level representations: fixed-capacity arrays for thread lists and an integer generation-timestamp seen set (membership is `seen[pc] == gen`, reset is `gen++`) proved never to overflow for the PikeVM.
- **Templated components under contracts.** Allocators (V8 Zone allocator vs. `malloc` vs. a ~20-line recycling allocator), character descriptors (flat vs. tree), string views (8-bit Latin-1 vs. 16-bit UTF-16), seen sets (bitset vs. generation array), and prefix acceleration (Muła's SIMD string search) plug into the Clight lowering via verified interfaces.
- **Position-independent bytecode and V8 integration.** Storing offsets instead of pointers lets V8's moving GC relocate bytecode and metadata with zero fixups. Wiring the derived matcher into V8 under a `/L` flag took ~500 LOC (~130 LOC for bytecode/descriptor adaptation) and ran ~20% faster on average than V8's unverified `/l` PikeVM (largely by storing thread pointers instead of copying threads by value).
- **Cheap extensibility for predicated forks.** Adding Linden's predicated `Fork` annotations (checking a character descriptor before spawning both branches) required only a `Branch` representation case and one relational-compilation lemma, giving 25–30% average speedup on the 13 affected rebar inputs (up to 2× on alternation-heavy patterns).
- **Performance vs. verified and unverified baselines.** On the rebar counting suite (excluding `/i` and `/u`), the derived matcher is ~7× faster (5–15×) than Lean-Regex without prefix acceleration (4–800× with it), and faster than Rust's `regex` PikeVM on ~1/3 of inputs without prefix acceleration (~1/4 with it).

## Caveats

The matcher does not yet support case-insensitivity (`/i`), Unicode mode (`/u`), or lookarounds (V8's `/l` supports lookarounds). Functional correctness is proved end-to-end (Warblre to Clight), but worst-case linear time complexity is only observed empirically, not formally proved on the Clight code. Step 0 (reshaping the Gallina source into the EDSL) is still manual. The trusted computing base includes the Rocq kernel, Warblre and Clight specifications, CompCert's Clight-to-C printer, downstream C compilers/linkers, and any unverified external runtime components (such as V8's Zone allocator). Rust's `regex` crate still wins on multi-prefix acceleration, bounded repetitions (where Linden's bytecode compiler emits suboptimal code), and literal-union tries.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.28652
- PDF: https://arxiv.org/pdf/2612.28652.pdf
