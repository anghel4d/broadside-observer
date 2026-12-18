---
title: "A Compiler for Position-independent KV Cache Reuse"
authors:
  - "Leonardo Hernandez Cano"
  - "Jacob LoRocco"
  - "Hendrik Strobelt"
  - "Armando Solar-Lezama"
  - "Nathan Fulton"
year: 2026
venue: "arXiv preprint, cs.PL, v1 (17 Dec 2026); Massachusetts Institute of Technology, IBM Research, and MIT-IBM Watson AI Lab"
arxiv: "2612.28635"
doi: null
source: "https://arxiv.org/abs/2612.28635"
version_reviewed: "arXiv v1 PDF read 2026-12-18: abstract, 1 (introduction and overview of SpanLM/SpanIR/SpanCompiler), 7 (pipeline preservation theorem), 8 (validation on 111 ported programs, FastChat verbosity case study, LM-judge quality check, and oracle simulation), 9 (related work), and 10 (conclusion and limitations). Formal appendices A–N were skimmed"
topics:
  - "agent-tokenization-and-caching"
  - "typed-programming-systems"
  - "embedded-scripting-dsls"
seed_rank: 2915
seed_batch: "frontier-2026-12-18"
reviewed: "2026-12-18"
pool: "language"
relevance_score: 8
lineage: agent-kv-serving
cites:
  - title: "SGLang: Efficient Execution of Structured Language Model Programs"
    url: "https://arxiv.org/abs/2312.07104"
    year: 2024
    arxiv: "2312.07104"
    doi: null
  - title: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
    url: "https://arxiv.org/abs/2309.06180"
    year: 2023
    arxiv: "2309.06180"
    doi: null
  - title: "CacheBlend: Fast Large Language Model Serving for RAG with Cached Knowledge Fusion"
    url: "https://arxiv.org/abs/2405.16444"
    year: 2024
    arxiv: "2405.16444"
    doi: null
see:
  - "083-sglang-efficient-execution-of-structured-language-model-prog"
  - "002-efficient-memory-management-for-large-language-model-serving"
  - "185-cacheblend-fast-large-language-model-serving-for-rag-with-ca"
  - "1142-recache-efficient-kv-cache-reuse-and-compression-for-tool-aug"
  - "2898-just-redefine-the-portal-freeing-agent-context-management-from-prefix-cache-awareness"
---

# A Compiler for Position-independent KV Cache Reuse

## One-sentence takeaway

SpanLM, SpanIR, and the JIT optimizing compiler SpanCompiler give programs calling language models with position-independent KV caching a formal operational semantics, symbolic peak-KV and latency cost bounds, and semantics-preserving cache-lifetime rewrites—cutting peak device GPU memory by 27% (geometric mean across 111 ported programs) at 1.25× latency under the memory objective.

## Why it matters here

Modern agent workflows rarely stay inside a single linear chatbot prefix: they recombine retrieved documents, tool outputs, scratchpads, and sub-agent results across branches, where prefix caching breaks down. Where card 2898 (PORTAL) decouples context edits from prefix caching at the serving protocol, SpanCompiler tackles the language and compiler layer: treating reusable KV spans as first-class values with explicit scopes, `detach` barriers, and static rematerialization/free placement (analogous to Checkmate in training). For Broadside's agent harnesses and for `ano`'s interest in typed, resource-aware embedded DSLs, this is a clean PL blueprint for turning KV-cache lifetime management from ad-hoc runtime heuristics into a sound compile-time pass. The Broadside reading is this card's, not the paper's.

## Key ideas

- **SpanLM and SpanIR.** SpanLM formalizes an idealized model of position-independent KV cache reuse where a *span* is a unit of content whose KV state can be composed in any prompt position. SpanIR exposes spans, ordered span compositions (scopes), and explicit `detach` (re-rooting a prompt to compute a fresh unified cache) as a typed intermediate representation with explicit data dependencies.
- **Symbolic resource bounds and JIT rewriting.** Using static analysis over SpanIR, SpanCompiler derives symbolic bounds on peak KV memory, work, and latency, then rewrites span construction order and places explicit cache frees/rematerializations to minimize the chosen objective (memory or latency) with a preservation guarantee ($\text{Beh}(Q) \subseteq \text{Beh}(f)$ assuming preserving Python lowering and emission).
- **Corpus evaluation across 111 programs.** Ported from SGLang, Parrot, DSPy, VerbAlg, Mellea, and FastChat and executed on existing approximate position-independent caching substrates, SpanCompiler reduces peak device GPU memory by 27% (geometric mean) when optimizing for memory (at 1.25× latency), and is roughly latency-neutral (0.96× latency) when optimizing for latency; a Qwen3-32B judge found output quality preserved in 98% of comparisons.
- **Fragmentation diagnosis via `detach`.** On the eight FastChat judge programs, highly fragmented span prompts caused real approximate runtimes to emit 2.12× as many output tokens as automatic prefix caching (versus 1.01× across the full corpus); inserting a single manual `detach` on the fragmented prompt restored verbosity to 0.99× and eliminated the slowdown.

## Caveats

- **Idealized vs. real substrates.** SpanCompiler assumes the underlying model satisfies idealized position-independent caching semantics; real approximate runtimes add overhead and can degrade into verbosity on heavily fragmented prompts, which the compiler does not yet detect or insert `detach` for automatically.
- **Neutral latency and loose bounds.** Under the latency objective, wall-clock speedup is essentially neutral (0.96×), and optimization is driven by symbolic upper bounds that can be looser than actual execution costs.
- **Porting rubric and unverified Python boundary.** Five corpus programs had to be held out (interactive loops, full-vocabulary next-token queries, separate reasoning channels), ported programs required stripping per-call generation settings such as temperature, and the preservation of Python lowering/emission is asserted rather than formally proved.

## Links

- [arXiv abstract](https://arxiv.org/abs/2612.28635)
- [arXiv PDF](https://arxiv.org/pdf/2612.28635.pdf)
