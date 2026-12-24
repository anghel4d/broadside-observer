---
title: "Static Types, Fast Bytecode: Compile-Time Specialisation in a Reference-Counted Virtual Machine"
authors:
  - "Ayushman Bhattacharya"
  - "Anwesha Chakraborty"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.35530"
doi: null
source: "https://arxiv.org/abs/2612.35530"
version_reviewed: "arXiv v1 PDF. Abstract, introduction and contributions, evaluation measurement and threats excerpts"
topics:
  - "bytecode-interpreters"
  - "static-typing"
  - "reference-counting"
  - "copy-on-write"
  - "value-representation"
seed_rank: 2958
seed_batch: "frontier-2026-12-24"
reviewed: "2026-12-24"
pool: "languages"
relevance_score: 8
---

# Static Types, Fast Bytecode: Compile-Time Specialisation in a Reference-Counted Virtual Machine

## One-sentence takeaway

A statically typed bytecode VM can specialise at compile time, with no profiling or JIT, and in Plumlang this made the interpreter 2.81x faster than its baseline; NaN-boxing added no speed once instructions were typed.

## Why it matters here

ano is a typed array language with its own execution costs to choose: this gives a taxonomy (local types, whole-program facts, ownership, representation) and a warning that compact values should be justified by memory, not speed. The ano bridge is mine.

## Key ideas

- Reference count of one licenses in-place update under copy-on-write; bytecode stays immutable so isolates can share it.
- Ten specialisations measured cumulatively with hardware counters and bootstrap confidence intervals: 2.49x fewer retired instructions, up to 7.09x speedup.
- Reported 3.63x faster than CPython 3.14 and 2.09x faster than Node.js with JIT disabled.
- 8-byte NaN-boxed values: geometric-mean time unchanged, up to 40% less memory.
- A C-compiler conditional move, invisible to instruction counts, more than halved one loop's speed.

## Caveats

- Eleven small benchmarks in the authors' own language.
- Measured on a development laptop without a fixed clock.
- Code placement alone moved cycles by up to 15% during development.

## Links

- Abstract: https://arxiv.org/abs/2612.35530
- PDF: https://arxiv.org/pdf/2612.35530
