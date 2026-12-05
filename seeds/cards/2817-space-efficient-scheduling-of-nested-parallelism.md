---
title: "Space-Efficient Scheduling of Nested Parallelism"
authors:
  - "Girija J. Narlikar"
  - "Guy E. Blelloch"
year: 1999
venue: "ACM Transactions on Programming Languages and Systems 21(1), 138–173, January 1999 (earlier version at PPoPP 1997)"
arxiv: null
doi: "10.1145/314602.314607"
source: "https://www.cs.cmu.edu/~guyb/papers/toplas98.pdf"
version_reviewed: "Author PDF of the TOPLAS article from Blelloch's CMU page, read for the abstract, introduction, algorithm description, theorem statements, experimental setup and summary; the proofs and appendix were skimmed"
topics:
  - "scheduling"
  - "nested-parallelism"
  - "space-bounds"
  - "fork-join"
  - "depth-first-order"
  - "memory-threshold"
  - "lightweight-threads"
seed_rank: 2817
seed_batch: "archive-2026-12-06"
reviewed: "2026-12-06"
pool: "systems"
relevance_score: 7
lineage: work-stealing-schedulers
cites:
  - title: "Scheduling Multithreaded Computations by Work Stealing"
    url: "https://doi.org/10.1145/324133.324234"
    year: 1994
    arxiv: null
    doi: "10.1145/324133.324234"
  - title: "Cilk: An Efficient Multithreaded Runtime System"
    url: "https://doi.org/10.1145/209936.209958"
    year: 1995
    arxiv: null
    doi: "10.1145/209936.209958"
  - title: "Provably Efficient Scheduling for Languages with Fine-Grained Parallelism"
    year: 1995
    arxiv: null
    doi: null
  - title: "Space-Efficient Scheduling of Multithreaded Computations"
    year: 1993
    arxiv: null
    doi: null
  - title: "Multilisp: A Language for Concurrent Symbolic Computation"
    year: 1985
    arxiv: null
    doi: null
  - title: "Lazy Task Creation: A Technique for Increasing the Granularity of Parallel Programs"
    year: 1991
    arxiv: null
    doi: null
see:
  - "200-scheduling-multithreaded-computations-by-work-stealing"
  - "430-cilk-an-efficient-multithreaded-runtime-system"
---

# Space-Efficient Scheduling of Nested Parallelism

## One-sentence takeaway

AsyncDF schedules fine-grained nested-parallel (fork-join and nested data-parallel) programs so that total memory stays within `S1 + O(K·D·p)`, the serial space plus an additive term in depth D and processor count p, rather than Cilk-style `p·S1`. It does this by keeping execution close to the serial depth-first order and preempting a thread once it has allocated a tunable K bytes, with K trading running time against memory.

## Why it matters here

Anoptic's job system will spawn far more tasks than cores, and in a frame-budgeted engine the memory high-water mark matters as much as throughput. This paper is the classic statement of the other axis of scheduler design: instead of per-worker deques that may multiply live memory by p, it prioritizes ready threads by their serial depth-first order and gives each a memory budget. For arena-per-frame allocation this suggests a concrete policy, charging tasks against a per-task allocation counter and yielding when it is exhausted, so peak arena use stays near the serial peak. That reading is mine. The paper targets general nested-parallel languages on a shared-memory SMP, not game frames.

## Key ideas

- **The bound.** For a computation with work W, depth D and serial (1DF) space S1, AsyncDF with a serial scheduler uses at most `S1 + O(K·D·p)` space, including scheduler space. With K a small constant this is `S1 + O(D·p)`, asymptotically below `p·S1` when D is much smaller than S1, which the authors note holds for programs with ample parallelism, including all of NC.
- **Memory threshold K.** In practice each thread keeps a counter of its net allocation and runs nonpreemptively until it would exceed K (or it suspends). The processor then takes a new thread in a nonblocking way from a work queue ordered by serial depth-first priority. Threads making large block allocations are delayed by effectively lowering their priority. For blocked recursive 1024×1024 matrix multiply on 8 processors, K of 500–2000 bytes gave both good time and low memory.
- **Parallelized scheduler.** A serialized scheduler bottlenecks at high p. The parallel version gets `S1 + O(K·D·p·log p)` space and `O(W/p + Sa/(pK) + D·log p)` time, where Sa is total allocation, so `O(W/p + D·log p)` when Sa = O(W).
- **Practice.** A runtime on the SGI Power Challenge showed lower maximum live data than previous schedulers at comparable speedups. The summary mentions follow-up work adding the scheduler to Solaris Pthreads, and planned per-processor ordered queues to cut contention.

## Caveats

This is 1990s SMP work. The single prioritized global queue costs contention and locality, which work-stealing deques avoid, and the authors list per-processor queues as future work. The bounds assume the nested-parallel (series-parallel DAG) model and count space in the paper's own action model. I did not check the proofs. The arena and job-system bridge is my reading. The paper cites the FOCS 1994 version of Blumofe and Leiserson; the linked card and DOI are the 1999 JACM version of the same work.

## Links

- DOI: https://doi.org/10.1145/314602.314607
- PDF (author copy, CMU, as read): https://www.cs.cmu.edu/~guyb/papers/toplas98.pdf
- Mirror PDF (CMU): https://www.cs.cmu.edu/~blelloch/papers/toplas98.pdf
