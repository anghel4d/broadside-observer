---
title: "Rill: Reclaiming Memory from Live Agent MicroVMs"
authors:
  - "Xinkui Zhao"
  - "Yifan Zhang"
  - "Ruixin Huang"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.40713"
doi: null
source: "https://arxiv.org/abs/2612.40713"
version_reviewed: "arXiv v1 HTML. Abstract, introduction, related work"
topics:
  - "agent-sandboxes"
  - "microvms"
  - "memory-reclamation"
  - "huge-pages"
  - "operating-systems"
seed_rank: 2975
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "systems"
relevance_score: 8
---

# Rill: Reclaiming Memory from Live Agent MicroVMs

## One-sentence takeaway

Rill is a Linux host and guest-host memory manager that reclaims memory from live agent microVMs while they wait for the model, keeping huge pages intact and restoring single 4 KiB pages on demand, so hundreds of concurrent agent VMs per host keep running without the memory stalls of a stock kernel.

## Why it matters here

Agent workloads alternate short tool bursts with multi-second waits, and the memory of a waiting sandbox is mostly idle but not disposable. Rill's lesson is about granularity: a tool boundary does not authorize discarding persistent state, and evicting a 2 MiB huge page does not mean the next call needs all of its subpages. Tracking activity per VM and preserving large pages across the guest-host boundary is a concrete recipe for dense sandbox hosts.

## Key ideas

- On the host, Rill combines per-VM tool activity with MGLRU page generations, maps verified zero snapshot extents for huge-page allocation, and evicts intact huge pages with batched Arm TLB invalidations.
- Cold compressed objects are packed into 256 KiB sequential SSD writes via compressed log writeback (CLW); single 4 KiB pages are restored on demand under a unified pressure controller.
- A layout-aware, no-split handoff across the guest-host boundary groups per-invocation allocations to coalesce intact 2 MiB blocks and returns verified free subpages only in already-fragmented blocks.
- On a 384-CPU, 1 TiB Arm server, Rill completed 720/768 OSWorld desktop trajectories without a failed step, versus 0/768 on stock openEuler Linux 6.6 (memory PSI 0.48% vs. 45.2%).
- On WebArena it completed 751/768 trajectories versus 698/768 (PSI 0.68% vs. 29.0%; shell p99 78.9 s vs. 171.0 s).
- In controlled replays, guest handoff caused zero THP splits and cut tool time by 18.2% on OSWorld and 25.1% on WebArena.

## Caveats

- At 768 VMs, guest handoff raised OSWorld successor p99 from 12.94 to 14.23 s, and WebArena showed no handoff gain.
- Evaluated on one Arm server with block-backed SATA storage; Rill does not do idle prediction or cross-VM deduplication.
- The stock-kernel baseline collapses on OSWorld, so part of the gain is avoiding memory pressure rather than faster execution.

## Links

- Abstract: https://arxiv.org/abs/2612.40713
- HTML: https://arxiv.org/html/2612.40713
- PDF: https://arxiv.org/pdf/2612.40713
