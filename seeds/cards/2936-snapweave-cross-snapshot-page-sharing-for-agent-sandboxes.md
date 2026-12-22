---
title: "SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes"
authors:
  - "Zhanbo Wang"
  - "Kai Lv"
  - "Jiangyun Zhu"
  - "Chengguang Xu"
  - "Feng Jin"
  - "Mingyu Li"
year: 2026
venue: "arXiv:2612.30388, December 2026"
arxiv: "2612.30388"
doi: null
source: "https://arxiv.org/abs/2612.30388"
version_reviewed: "arXiv abstract and selected passages of the HTML full text"
topics:
  - "sandboxes"
  - "memory-snapshots"
  - "page-cache"
  - "copy-on-write"
seed_rank: 2936
seed_batch: "frontier-2026-12-22"
reviewed: "2026-12-22"
pool: "systems"
relevance_score: 8
cites: []
see: []
---

# SnapWeave: Cross-Snapshot Page Sharing for Agent Sandboxes

## One-sentence takeaway

SnapWeave shares inherited pages across microVMs restored from different memory snapshots by routing page faults to one canonical source file, cutting memory footprint 9.9-30.6% for three concurrent checkpoints.

## Why it matters here

Agent sandboxes that branch and resume are part of the harness stack, and the immutable-snapshot plus fault-routing idea carries over to arenas and copy-on-write world states.

## Key ideas

- Linux's inode-indexed page cache duplicates pages that reflinked snapshot files share on disk.
- Snapshots are immutable and privately mapped, so sharing can move to page-fault routing.
- An offline index built from filesystem extents (FIEMAP) records each shared range without changing the snapshot format.
- About 40% fewer snapshot bytes read on sequential restores; at most 4.8% added latency provisioning 64 VMs, 2.1x faster than per-range mappings.

## Caveats

Needs a kernel module and host kernel patches (about 4K lines total); implemented on CubeSandbox with XFS extent metadata. Evaluated on ten tasks.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.30388
- PDF: https://arxiv.org/pdf/2612.30388
