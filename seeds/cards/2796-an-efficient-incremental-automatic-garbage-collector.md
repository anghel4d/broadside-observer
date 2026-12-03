---
title: "An Efficient, Incremental, Automatic Garbage Collector"
authors:
  - "L. Peter Deutsch"
  - "Daniel G. Bobrow"
year: 1976
venue: "Communications of the ACM 19(9), 522–526, September 1976"
arxiv: null
doi: "10.1145/360336.360345"
source: "https://people.cs.umass.edu/~emery/classes/cmpsci691s-fall2004/papers/p522-deutsch.pdf"
version_reviewed: "Full CACM text via a course-hosted PDF (UMass, Berger CMPSCI 691S, 2004), read end to end except the tail of the compaction pseudocode, which pdftotext mangled; ACM's own PDF returned 403 from the box"
topics:
  - "garbage-collection"
  - "reference-counting"
  - "deferred-reference-counting"
  - "transaction-log"
  - "copying-collection"
  - "compaction"
  - "lisp"
seed_rank: 2796
seed_batch: "archive-2026-12-04"
reviewed: "2026-12-04"
pool: "languages"
relevance_score: 7
lineage: memory-reclamation
cites:
  - title: "Structure of a LISP system using two-level storage"
    url: "https://doi.org/10.1145/363162.363185"
    year: 1967
    arxiv: null
    doi: "10.1145/363162.363185"
  - title: "A LISP garbage-collector for virtual-memory computer systems"
    url: "https://doi.org/10.1145/363269.363280"
    year: 1969
    arxiv: null
    doi: "10.1145/363269.363280"
see:
  - "1859-perceus-garbage-free-reference-counting-with-reuse"
  - "252-concurrent-reference-counting-and-resource-management-in-wai"
  - "030-region-based-memory-management"
---

# An Efficient, Incremental, Automatic Garbage Collector

## One-sentence takeaway

Deutsch and Bobrow keep reference counts *out of the objects*. Pointer creation and destruction are appended to a sequential transaction log, and a hashed table holds only the exceptional counts: a multi-reference table (MRT) for cells with two or more references, and a zero-count table (ZCT) for cells referenced only from the stack or not at all. That makes reclamation cost proportional to pointer updates rather than to live data, and a rarely run linearizing copying collector handles cycles and compaction.

## Why it matters here

This is the original deferred-reference-counting design. Stack and register references are not counted, and cells whose count reaches zero are kept in a table and checked against the stack later. The same shape shows up in modern RC systems and in Perceus-style "garbage-free" RC. Anoptic's arena discipline (reset a region wholesale) and this paper's observation that "allocated space tends to be used in a somewhat stack-like manner" argue from the same data. The paper also gives a concrete design for *counts stored outside the data*, which matches a structure-of-arrays layout: counts live in side tables, not in the cells. The Anoptic and SoA reading is mine, not the authors'.

## Key ideas

- **Premise from measurement.** Citing Clark and Green's empirical study of Lisp, new cells are usually "nailed down" by another cell very soon or abandoned, and only 2–10 percent of cells are ever referenced by more than one cell. The design bets on those statistics.
- **Transaction file.** Instead of adjusting a count in the object at every pointer store, the system logs three transaction kinds (allocate, create pointer, destroy pointer) to a sequential file and folds them into the tables at intervals. Variable bindings are deliberately excluded from transaction overhead.
- **MRT and ZCT.** Only cells with count ≥ 2 get an MRT entry. Cells with no heap references go in the ZCT. A variable reference table (VRT) built from the stack is scanned against the ZCT, and anything the VRT doesn't mention is reclaimable. Freeing a cell enqueues decrements for what it points to, and the paper suggests processing these on the spot or deferring them to spread out disk traffic.
- **Cancel pairs in the buffer.** Hash the in-core buffer of the log by address so an "allocate" immediately followed by a "create" cancels, and an "allocate" with no later reference when the buffer is flushed (checked against a stack scan) is reclaimed right away. The authors estimate the stack scan at tens of milliseconds, comparable to a disk write of the buffer.
- **Linearizing collector.** For cycles and compaction, a rarely run tracing copy in the Minsky and Fenichel–Yochelson tradition. Unlike Fenichel–Yochelson, only multiply referenced cells need a mark and a relocation slot, which sits in the expanded MRT. This matters when cells are too small for even one full address.
- **Incremental compaction.** "Draw a line" at the last compaction and linearize only newer data. Old-to-new pointers are the roots, found by a linear sweep or by recording them.

## Caveats

The paper is a design proposal with a few pages of argument and pseudocode. It reports no benchmark, and the quantitative case rests on Clark and Green's list statistics and the authors' time estimates. The design is aimed at Lisp with two-level (core plus disk) storage, so some of the engineering motivation (paging, 1976 hardware) is obsolete. Stack and register references are handled by scanning, so it is not a free "no pauses" scheme, and the paper concedes the stack must be in core and scanned. Concurrency (multiple mutators) is not considered. I could not read the last lines of the `compactor` pseudocode cleanly because of PDF text extraction, though the prose around it is clear. The mapping to Anoptic and SoA is my reading.

## Links

- DOI: https://doi.org/10.1145/360336.360345
- PDF (course-hosted copy, as read): https://people.cs.umass.edu/~emery/classes/cmpsci691s-fall2004/papers/p522-deutsch.pdf
- ACM Digital Library: https://dl.acm.org/doi/10.1145/360336.360345
