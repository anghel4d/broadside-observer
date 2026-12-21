---
title: "How to Shadow Every Byte of Memory Used by a Program"
authors:
  - "Nicholas Nethercote"
  - "Julian Seward"
year: 2007
venue: "Proceedings of the 3rd International Conference on Virtual Execution Environments (VEE '07), pp. 65–74"
arxiv: null
doi: "10.1145/1254810.1254820"
source: "https://valgrind.org/docs/shadow-memory2007.pdf"
version_reviewed: "Valgrind official author PDF (10 pages), read in full: Sections 1–2 (shadow memory & Memcheck A/V bits), Section 3 (baseline M0 two-level 64K×64KB table, DSM copy-on-write, 64-bit & multithreading), Section 4 (optimizations M1–M4: fast-path loads/stores, range-setting, stack-pointer fast paths, 2-bit compressed V bits + secondary V-bit table), Section 5 (SPEC CPU2000 evaluation), Sections 6–7"
topics:
  - "shadow-memory"
  - "dynamic-binary-instrumentation"
  - "valgrind"
  - "memory-safety"
  - "data-structures"
  - "runtime-systems"
seed_rank: 2928
seed_batch: "archive-2026-12-20"
reviewed: "2026-12-20"
pool: "systems"
relevance_score: 8
lineage: memory-safety-instrumentation
cites:
  - title: "Valgrind: A Framework for Heavyweight Dynamic Binary Instrumentation"
    url: "https://doi.org/10.1145/1250734.1250746"
    year: 2007
    arxiv: null
    doi: "10.1145/1250734.1250746"
  - title: "Using Valgrind to Detect Undefined Value Errors with Bit-Precision"
    url: "https://www.usenix.org/conference/2005-usenix-annual-technical-conference/using-valgrind-detect-undefined-value-errors-bit"
    year: 2005
    arxiv: null
    doi: null
  - title: "Pin: Building Customized Program Analysis Tools with Dynamic Instrumentation"
    url: "https://doi.org/10.1145/1065010.1065034"
    year: 2005
    arxiv: null
    doi: "10.1145/1065010.1065034"
see:
  - "970-continuous-fuzzing-with-libfuzzer-and-addresssanitizer"
---

## One-sentence takeaway

Nethercote and Seward detail Memcheck's two-level copy-on-write shadow memory table and 2-bit compressed V-bit encoding, achieving an 8.9× speedup and 8.5× memory reduction over a naive shadow implementation while preserving bit-exact definedness tracking across arbitrary 32- and 64-bit address spaces.

## Why it matters here

Custom arena allocators, unsafe FFI boundaries, and bit-packed ECS components in Anoptic and `ano` benefit from lightweight metadata-per-byte tracking (for debug sanitizers, taint/provenance, or sparse dirty-bitmaps). The two-level DSM copy-on-write table plus common-case 2-bit compression with an overflow hash table for rare partial bytes is a reusable systems pattern whenever dense per-byte metadata is mostly uniform.

## Key ideas

- **Two-level page-table layout with distinguished secondary maps (DSMs).** A 32-bit address space is split into 64K chunks of 64 KB indexed by a 64K-entry Primary Map (`PM[a >> 16]`). Unallocated or uniform chunks point to immutable read-only DSMs (`NOACCESS`, `UNDEFINED`, `DEFINED`); writes trigger copy-on-write allocation only when a chunk becomes heterogeneous. On 64-bit machines, a direct PM covers the low 32 GB (512K entries) and an auxiliary tree handles higher addresses.
- **Compressed V bits (M4) kill the 9-bit-per-byte tax.** Full bit-precise tracking normally needs 1 A-bit + 8 V-bits per byte, yet >99.9% of bytes are wholly unaddressable, wholly undefined, or wholly defined. Compressing each byte's state into **2 bits** (`00` NOACCESS, `01` UNDEFINED, `10` DEFINED, `11` PARTDEFINED) and spilling only the rare `PARTDEFINED` bytes into a secondary hash table shrinks mean shadow memory by **4.29×** and speeds execution by **1.16×** (enough to retire Valgrind's stripped-down Addrcheck tool).
- **Stacked engineering optimizations (M0 → M4).** Specializing aligned multi-byte loads/stores (M1), bulk range-setting for `malloc`/`free`/`mmap` by swapping DSM pointers instead of writing byte-by-byte (M2), and dedicated fast paths for frequent stack-pointer adjustments (M3) combine with M4 to deliver **8.9× faster** execution (mean slowdown **22.2×** on SPEC CPU2000) and **8.5× smaller** shadow memory than M0.
- **Robustness invariants.** Shadow memory itself is never shadowed, client corruption is mitigated via Valgrind's address-space layout, and multi-threaded clients remain safe under Valgrind's serialized thread scheduling without per-access locks.

## Caveats

Mean slowdown is still 22.2× (dominated ~50/50 by shadow operations and Valgrind's DBI overhead), making it a debug/verification tool rather than an always-on production runtime. Thread safety relies on Valgrind's global thread serialization; true concurrent multi-threaded shadow access (as in ThreadSanitizer or hardware-assisted sanitizers) requires atomic updates or per-thread shadow state. The 64-bit low-32 GB fast-path threshold reflects 2007 address-space layouts and had to be expanded on modern systems with ASLR and large heaps.

## Links

- Valgrind official PDF: https://valgrind.org/docs/shadow-memory2007.pdf
- DOI (VEE '07): https://doi.org/10.1145/1254810.1254820
