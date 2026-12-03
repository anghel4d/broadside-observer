---
title: "Lightning-Speed Futexes"
authors:
  - "Jean-Pierre Lozi"
  - "Julia Lawall"
year: 2026
venue: "arXiv cs.OS, 2 Dec 2026 (Inria)"
arxiv: "2612.03917"
doi: null
source: "https://arxiv.org/abs/2612.03917"
version_reviewed: "arXiv v1 (PDF)"
topics:
  - "futex"
  - "barriers"
  - "abortable-locks"
  - "ticket-locks"
  - "parallel-wakeup"
  - "linux-kernel"
  - "spin-vs-block"
seed_rank: 2792
seed_batch: "craft-2026-12-03"
reviewed: "2026-12-03"
pool: "systems"
relevance_score: 8
lineage: concurrent-data-structures
cites:
  - title: "Lightning-Speed Futexes"
    url: "https://arxiv.org/abs/2612.03917"
    year: 2026
    arxiv: "2612.03917"
    doi: null
see:
  - "1493-algorithms-for-scalable-synchronization-on-shared-memory-multiprocessors"
---

# Lightning-Speed Futexes

## One-sentence takeaway

The Linux futex wake-all path, unchanged in structure since 2002, does three serial things: it queues for the bucket lock behind the very waiters it is about to release, walks the waiter list, and wakes n−1 threads one by one. This patch to Linux 6.19 makes each step cheap. An *abort gate* in front of the bucket's qspinlock lets the waker cancel every queued acquisition ahead of it in constant time. A same-key flag allows a constant-time bulk detach of the whole waiter list. Woken threads are recruited to wake others, so the critical path becomes logarithmic. Barrier-heavy applications run 2.1× faster on geometric mean (peaks 4.4× and 6.2×) on six Intel/AMD/ARM servers.

## Why it matters here

Anoptic's job system and GRID COMMAND's lockstep tick are barrier-shaped: every frame, N workers finish a phase and the last one releases everyone. The usual answer is "spin for a while, then park", with an arbitrary budget. This paper takes the other route, *make blocking cheap*, and shows where the time actually goes. Sleeping barriers reach 78% of spinning-waiter performance while staying robust to oversubscription. The tree-of-wakers idea transfers straight to a user-space barrier or an event-count on the engine's buses: the first woken thread wakes the next batch. So does the "abort the queue ahead of you because the condition already changed" gate. The kernel patch also explains why a game's pthread barriers get slower with core count (11–63× from 2 threads to a full machine on mainline). The engine applications are my reading.

## Key ideas

- **Cost model.** (1) The waker waits on a FIFO bucket lock behind waiters that no longer need to wait. (2) Collecting waiters is linear in the bucket's size. (3) Wake-ups are serial, choosing a CPU and runqueue for each thread.
- **Abort gate, not abortable lock.** Only waiter enqueues and wake-alls go through the gate, and every other futex op takes the qspinlock unchanged. The gate is activated per bucket and deactivates after λ·N_cpu contended entries with no wake-all (λ = 4). An aborted waiter re-reads the futex word, so aborting the waiter of a different futex in the same bucket is safe. An aborted acquisition retries on the plain qspinlock, so it is aborted at most once and cannot starve.
- **Two gate designs.** The *ticket* gate (94-line header) adds a `skip_to` field so a wake-all can jump `serving` past all queued tickets. The *queue* gate (334 lines) makes each waiter spin on a private pool word plus `skip_to`, avoiding the broadcast invalidation that pushed Linux from ticket locks to MCS. Queue beats ticket by up to 91% (amd-256) when the gate is the bottleneck.
- **Bulk detach and parallel wake.** If all waiters share a key and bitset, the whole list is detached in one step. Woken threads then each wake a batch (N = 4) of the remaining sleepers, forming a tree.
- **Ablation.** In the NAS ablation (queue gate), disabling the abort gate removes most of the gain (one class-A row drops from 1.33× to 1.04×), while disabling the parallel wake costs less (1.22×). That is my reading of a table that extracted poorly from the PDF. Parameter sweeps (batch 1–12, linger factor, pool budget ρ = 4 cache lines) had little impact.

## Caveats

This is a kernel patch (1,284 lines, 738 in `kernel/futex/`), not a library, and I found no public code link or upstream submission in the paper. The evaluation is OpenMP/HPC (NAS, Rodinia, GAPBS, oneDNN, proxy apps) on 80–512-thread servers. Desktop-class 8–32-thread machines, where a game runs, are not the focus, and the gains grow with core count. The abort gate does nothing when waiters have long since fallen asleep; only the parallel wake helps there. I read the PDF's introduction, design, implementation and parameter sections and skimmed the per-application figures.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.03917
- PDF: https://arxiv.org/pdf/2612.03917
