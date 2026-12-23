---
title: "Borrow Calculus: a Sound Type System for Fine-grained Borrow Checking"
authors:
  - "Son Ho"
  - "Guillaume Boisseau"
  - "Aymeric Fromherz"
year: 2026
venue: "arXiv:cs.PL"
arxiv: "2612.35978"
doi: null
source: "https://arxiv.org/abs/2612.35978"
topics:
  - "borrow-checking"
  - "ownership-types"
  - "rust"
  - "lean"
  - "type-safety"
seed_rank: 2945
seed_batch: "craft-2026-12-23"
reviewed: "2026-12-23"
pool: "languages"
relevance_score: 9
lineage: ownership-types
cites: []
see: []
---

# Borrow Calculus: a Sound Type System for Fine-grained Borrow Checking

## One-sentence takeaway

An ownership type system that splits a mutable borrow into a current and a promised type and makes loans first-class types, proved sound in Lean against a low-level heap semantics, with a prototype Rust checker passing most of the rustc borrow-check suite.

## Why it matters here

ano's type-safety story needs a borrow/ownership discipline that is more expressive than Rust's without becoming unsound; a Lean-mechanized calculus covering polymorphism, function pointers, recursive and self-referential types is a ready blueprint for ano's checker design and its test corpus (reuse rustc's suite as a regression bar).

## Key ideas

- Mutable borrows carry two types: the current type and the promised type to be restored when the loan ends.
- Loans are first-class types, enabling patterns that rustc forces into unsafe code.
- Covers type polymorphism, function pointers, recursive datatypes and self-referential types.
- Soundness proved in Lean w.r.t. a low-level heap-based semantics.
- Prototype borrow checker for Rust supports the majority of the rustc borrow-checking test suite.

## Caveats

- 'Majority' of the suite, not all; which tests fail is not stated in the abstract.
- Rust-inspired core language; async, traits/unsafe interplay coverage unverified here.
- Reviewed from the arXiv abstract only.

## Links

- arXiv: [2612.35978](https://arxiv.org/abs/2612.35978)
- PDF: https://arxiv.org/pdf/2612.35978
