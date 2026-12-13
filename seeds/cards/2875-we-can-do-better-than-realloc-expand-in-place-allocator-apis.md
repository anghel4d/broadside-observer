---
title: "We can do better than realloc (expand-in-place allocator APIs)"
authors:
  - "belkadan (-dealloc blog)"
year: 2026
venue: "belkadan.com, -dealloc blog, 12 Dec 2026"
arxiv: null
doi: null
source: "https://belkadan.com/blog/2026/12/realloc/"
version_reviewed: "full post as fetched 2026-12-13"
topics:
  - "allocator-api"
  - "realloc"
  - "in-place-resize"
  - "hash-tables"
  - "pointer-stability"
seed_rank: 2875
seed_batch: "craft-2026-12-13"
reviewed: "2026-12-13"
pool: "engines"
relevance_score: 6
lineage: memory-allocators
cites:
  - title: "Virtual Memory in Practice (Memory Allocation Strategies, part 8)"
    url: "https://www.gingerbill.org/article/2026/12/11/memory-allocation-strategies-008/"
    year: 2026
    arxiv: null
    doi: null
see:
  - "2873-virtual-memory-in-practice-memory-allocation-strategies-parts-7-and-8"
  - "2716-blocks-with-ownership-cpu-and-gpu-memory-in-cpp"
---

# We can do better than realloc (expand-in-place allocator APIs)

## One-sentence takeaway

`realloc` bakes a `malloc` + `memcpy` + `free` into its meaning, so the caller loses its one real benefit (growing in place) whenever the copy is wasted or wrong; an `expand` call that only ever resizes in place, and reports failure otherwise, is both faster for structures like hash tables and safer, because a successful expand keeps every pointer valid.

## Why it matters here

Anoptic's allocators and ano's array runtime both need a "try to grow" primitive. The post argues that the right interface is `expand(ptr, new_size) -> bool`, with the caller choosing the fallback: rehash in place on success, rehash into a fresh table on failure, add a new rope link instead of copying, or run non-trivial move code for self-referential objects. It also lists which allocators already offer it, so we can wire it up today on top of mimalloc or jemalloc and make arena and virtual-memory allocators (2873) implement the same contract. The mapping onto our allocators is mine.

## Key ideas

- **Two problems with `realloc`.** Edge cases (size 0, failure, NULL) and, more importantly, a semantic copy that the caller could have done better, knowing how much actually needs copying.
- **Hash table expand.** In place: `rehash(buckets, old, buckets, new)`. Otherwise allocate, fill with EMPTY and rehash across. The `memcpy` in `realloc`'s slow path is wasted work either way, because the entries have to move to new positions anyway.
- **The correctness argument.** In-place growth keeps addresses, so pointers into the buffer stay valid. Self-referential objects (C++ types with non-trivial moves) cannot use `realloc` at all, but can use `expand`.
- **Who has it.** Windows `_expand`, mimalloc `mi_expand`, jemalloc `xallocx`, Zig `Allocator.resize`. Not glibc, not Apple's allocator, not ISO C (proposed in 2004), not POSIX, and not yet Rust's Allocator API, where in-place growth without invalidating pointers is blocked on LLVM semantics.
- **Footnotes worth keeping.** POSIX `reallocarray` adds overflow checks; C23 adds `free_sized` and `free_aligned_sized`.

## Caveats

An opinion and survey post, not a measured study: there are no benchmarks, and the author calls the hash-table gain a micro-optimization. Whether Clang and GCC treat `expand`-style calls correctly under their aliasing assumptions is raised as an open question, not answered. Author name not given on the fetched page beyond the blog handle.

## Links

- Post: https://belkadan.com/blog/2026/12/realloc/
- mimalloc (`mi_expand`): https://github.com/microsoft/mimalloc
- jemalloc (`xallocx`): https://github.com/jemalloc/jemalloc
