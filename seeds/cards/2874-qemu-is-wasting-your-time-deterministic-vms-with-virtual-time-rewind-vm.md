---
title: "QEMU is wasting your time: deterministic VMs with virtual time (Rewind VM and NixOS tests)"
authors:
  - "Farid Zakaria"
year: 2026
venue: "fzakaria.com blog, 11 Dec 2026; Rewind VM project site (rewindvm.dev)"
arxiv: null
doi: null
source: "https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time"
version_reviewed: "blog post and rewindvm.dev landing page (How it works section), both as fetched 2026-12-13"
topics:
  - "deterministic-execution"
  - "virtual-time"
  - "record-replay"
  - "keyframe-snapshots"
  - "test-infrastructure"
  - "kvm"
seed_rank: 2874
seed_batch: "craft-2026-12-13"
reviewed: "2026-12-13"
pool: "systems"
relevance_score: 7
cites:
  - title: "Rewind VM: deterministic Linux VMs you can scrub, rewind and fork"
    url: "https://rewindvm.dev"
    year: 2026
    arxiv: null
    doi: null
see:
  - "016-deterministic-lockstep"
  - "2695-devlog-10-a-replay-is-just-orders-and-a-seed-then-a-soldier-takes-a-step"
  - "465-virtual-time-time-warp-optimistic-distributed-simulation"
---

# QEMU is wasting your time: deterministic VMs with virtual time (Rewind VM and NixOS tests)

## One-sentence takeaway

A VM that is deterministic must own its clock, and a VM that owns its clock can skip idle time: under Rewind VM, the NixOS `atd` test, which sleeps 90 seconds, finishes in 91.1 s of virtual time but 2.06 s of wall time, and the same run can be replayed, scrubbed and forked because the clock, interrupts, timestamp counter and hardware RNG all move only when the VM hands control to Rewind.

## Why it matters here

GRID COMMAND already treats a match as a pure function of orders and a seed (cards 016, 2695). Rewind applies the same rule to a whole Linux machine and adds the two pieces a replay viewer needs: keyframe snapshots at fixed steps, and seeking by restoring the nearest keyframe and simulating forward. That is the design to copy for replay scrubbing and for "fork from this tick" debugging of desyncs. The other lesson is for our test suites: any test that waits on timers should run against a virtual clock the harness controls, so a 90-second wait costs nothing and a flaky failure fails the same way every time. These readings are mine; the post is about NixOS tests.

## Key ideas

- **Why the waits matter.** By the post's count, 1,424 of the 1,662 files under `nixos/tests` wait on something. A contributor found that 1,162 of the 1,247 tests in `nixosTests` already run under Rewind.
- **Virtual time.** The guest never sees the host clock. When it goes idle, time jumps to the next timer. QEMU can only do this with `-icount sleep=off`, which requires emulating every instruction and is slower than the sleep.
- **How determinism is enforced (project site).** One vCPU on stock KVM, so guest code runs on the real CPU. A small platform in the guest kernel delivers interrupts and advances time only at handoffs to Rewind; each handoff is a step. The inputs (a Nix closure or any root filesystem) are packed into a read-only erofs image.
- **Keyframes and seeking.** Every quarter second of guest work, at the same steps on every host, Rewind snapshots the machine through KVM's dirty-page log into a content-addressed page store (BLAKE3, zstd). Seeking restores the latest keyframe at or before the target step and runs forward.
- **Analysis falls out.** `rewind time` reports the critical path of a recorded run (for `atd`: 98% asleep in `clock_nanosleep`), and runs can be diffed from where they diverge and re-forked under 8 to 64 different schedules.

## Caveats

This is a short blog post and a product page, not a paper. The speed-ups are from a small sample of tests, and the only full numbers given are for `atd`. One vCPU means no parallel guest execution, and determinism depends on Rewind's guest-kernel platform. The engine and CLI are MIT-licensed; the desktop app is paid ($49 personal). I did not run Rewind.

## Links

- Post: https://fzakaria.com/2026/12/11/qemu-is-wasting-your-time
- Rewind VM: https://rewindvm.dev
- nixpkgs Rewind driver branch: https://github.com/NixOS/nixpkgs/compare/master...KiaraGrouwstra:nixpkgs:rewindvm-driver-vm
