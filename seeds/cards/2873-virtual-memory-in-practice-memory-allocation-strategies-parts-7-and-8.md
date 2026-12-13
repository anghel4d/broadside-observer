---
title: "Virtual Memory in Practice (Memory Allocation Strategies, parts 7 and 8)"
authors:
  - "gingerBill"
year: 2026
venue: "gingerbill.org, Memory Allocation Strategies series, parts 007 (Virtual Memory) and 008 (Virtual Memory in Practice), both 11 Dec 2026"
arxiv: null
doi: null
source: "https://www.gingerbill.org/article/2026/12/11/memory-allocation-strategies-008/"
version_reviewed: "both posts as fetched 2026-12-13 (part 008 read in full; part 007 read for section structure and background)"
topics:
  - "virtual-memory"
  - "arena-allocator"
  - "reserve-commit"
  - "guard-pages"
  - "magic-ring-buffer"
  - "mremap"
  - "sparse-tables"
seed_rank: 2873
seed_batch: "craft-2026-12-13"
reviewed: "2026-12-13"
pool: "engines"
relevance_score: 8
lineage: memory-allocators
cites:
  - title: "Virtual Memory (Memory Allocation Strategies, part 7)"
    url: "https://www.gingerbill.org/article/2026/12/11/memory-allocation-strategies-007/"
    year: 2026
    arxiv: null
    doi: null
see:
  - "337-molecular-matters-memory-allocation-series"
  - "343-per-frame-arena-allocation-patterns-in-games"
---

# Virtual Memory in Practice (Memory Allocation Strategies, parts 7 and 8)

## One-sentence takeaway

Treat "where memory is" and "whether it exists" as two separate decisions. Reserve far more address space than you need, commit pages only as you use them, and a set of C tricks follows from five portable calls (`vm_reserve`, `vm_commit`, `vm_decommit`, `vm_release`, `vm_protect`): an arena that grows without moving, arrays and pools whose elements never move, ID-indexed sparse tables with no hashing, guard pages, a double-mapped ring buffer with no wrap logic, and growth by remapping pages instead of copying bytes.

## Why it matters here

Anoptic is written in C, and most of its hard memory problems are about stable addresses and bounded growth: per-frame and per-level arenas, entity and component pools addressed by handle, upload and command ring buffers, and asset tables indexed by ID. This post is a recipe for each of those, with Windows, Linux and macOS code side by side, from the author of Odin, where the same operations live in `core:mem/virtual`. It goes one level below the allocator cards already in the library (337, 343): those assume a backing buffer, and this shows how to get one that never moves and costs nothing until touched. The fixed-address development-build trick (all program state in one reservation at the same address, so a snapshot is one write to disk) is directly useful for GRID COMMAND save states and hot-reload debugging. The game-side readings are mine.

## Key ideas

- **Portable layer first.** Five wrappers over `VirtualAlloc`/`VirtualFree`/`VirtualProtect` and `mmap`/`mprotect` (with `PROT_NONE` and `MAP_NORESERVE` for a reservation). Decommit on Linux and macOS is done by mapping a fresh anonymous range over the old one, so recommitted pages read as zero on every OS.
- **Growing arena that never moves.** Reserve a large range, commit in 1 MiB chunks as the offset passes the committed end. Resetting can decommit instead of just zeroing the offset, which returns physical memory and gives zeroed pages back for free.
- **Fixed addresses in development builds.** Put all state in one reservation at a chosen address; every interior pointer then means the same thing on every run, so save and restore need no serialization code.
- **Stable arrays and pools.** Reserve for the largest the array could ever be and commit on demand: pointers to elements stay valid forever, and a pool slot's handle can simply be its index.
- **Sparse tables.** A 32-bit ID with 8-byte entries is 32 GiB of address space and costs nothing to reserve. Untouched pages read from the shared zero page; lookup is `table[id]`.
- **Guard pages.** End an allocation exactly at a page boundary with an inaccessible page after it, so the first overrun faults at the offending instruction. The guard page costs address space but no RAM.
- **Double-mapped ring buffer.** Map the same `shm_open` object (a section object on Windows) twice back to back, so a read or write that runs off the end lands at the start (Fabian Giesen's "magic ring buffer").
- **Growing without copying.** `mremap` with `MREMAP_MAYMOVE` on Linux moves page-table entries rather than bytes. Windows and macOS need the shared-object double-mapping trick instead.
- **Costs.** First-touch page faults (pre-fault with `MAP_POPULATE` or by touching pages), TLB misses over large 4 KiB working sets (huge pages help), page tables that cost real memory when touches are sparse (one 4 KiB page table per 2 MiB touched), and Linux overcommit, which turns allocation failure into a later OOM kill.

## Caveats

This is an educational blog series, not a paper, and the author says the wrappers are approximations rather than what he would ship. There are no benchmarks. Some tricks (fixed addresses, double mapping, `mremap`) are platform-specific or need care with ASLR, and the posts do not cover consoles or mobile. Part 9 (how AMD64 and ARM64 implement this) was not out when this card was written. I read part 8 in full and part 7 only for its structure.

## Links

- Part 8, Virtual Memory in Practice: https://www.gingerbill.org/article/2026/12/11/memory-allocation-strategies-008/
- Part 7, Virtual Memory: https://www.gingerbill.org/article/2026/12/11/memory-allocation-strategies-007/
