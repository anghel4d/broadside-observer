---
title: "Verifying Distributed Systems with Self-Checking Workloads"
authors:
  - "Upamanyu Sharma"
  - "Joseph Tassarotti"
  - "M. Frans Kaashoek"
  - "Nickolai Zeldovich"
year: 2026
venue: "arXiv preprint (cs.DC), 9 Dec 2026"
arxiv: "2612.15270"
doi: null
source: "https://arxiv.org/abs/2612.15270"
version_reviewed: "v1"
topics:
  - "formal-verification"
  - "distributed-systems"
  - "linearizability"
  - "separation-logic"
  - "raft"
  - "deterministic-testing"
  - "lean"
  - "ai-written-proofs"
seed_rank: 2858
seed_batch: "craft-2026-12-11"
reviewed: "2026-12-11"
pool: "systems"
relevance_score: 7
cites:
  - title: "Grove: a Separation-Logic Library for Verifying Distributed Systems"
    url: "https://doi.org/10.1145/3600006.3613172"
    year: 2023
    arxiv: null
    doi: "10.1145/3600006.3613172"
  - title: "In Search of an Understandable Consensus Algorithm"
    url: "https://www.usenix.org/conference/atc14/technical-sessions/presentation/ongaro"
    year: 2014
    arxiv: null
    doi: null
  - title: "IronFleet: Proving Practical Distributed Systems Correct"
    url: "https://doi.org/10.1145/2815400.2815428"
    year: 2015
    arxiv: null
    doi: "10.1145/2815400.2815428"
  - title: "Porcupine: A fast linearizability checker written in Go"
    url: "https://github.com/anishathalye/porcupine"
    year: 2017
    arxiv: null
    doi: null
see:
  - "794-in-search-of-an-understandable-consensus-algorithm"
---

# Verifying Distributed Systems with Self-Checking Workloads

## One-sentence takeaway

Instead of asking developers to state theorems in separation logic or TLA+, Holt asks them to write a *self-checking workload* (SCW) — an ordinary Go program that spins up the cluster, fires random client operations under random reconfigurations, then asserts an end-to-end property such as "this history is linearizable" (via Porcupine) — and then has AI agents prove, in a Lean-checked concurrent separation logic built on Grove/Perennial/Iris, that the SCW can never panic under any interleaving, network loss/reordering or tolerated crash; on etcd this produced ~32k verified lines of Go with ~1M lines of proof and 138 trusted specs, and surfaced a stale-read linearizability bug in etcd's Raft that the authors' fix closed upstream.

## Why it matters here

GRID COMMAND's lockstep/rollback netcode, any Broadside replicated service, and Anoptic's job system all have the same shape: a deterministic core whose bugs live in rare interleavings, crashes and reorderings. The SCW idea is the useful transferable piece even if we never run Holt: write the correctness check *as an executable workload with an oracle* (a linearizability checker, a reference model, a desync detector), because that one artefact can serve as a fuzz/simulation test today and as the theorem statement if we later verify. It also reframes "LLM writes the proof" honestly — the human-auditable part is the short workload (a few hundred lines), the proof is checked by Lean, and the trusted base is listed explicitly. This is my framing for our stack, not a claim the paper makes about games.

## Key ideas

- **Theorem = "the SCW never fails".** The SCW quantifies over every choice the workload and environment can make (number of clients, operations, scheduling, message loss/reordering/retransmission, tolerated crashes). Proving no panic rules out Go runtime errors, data races (undefined behaviour in Holt's semantics), interface misuse, malformed messages and protocol/logic bugs that would break the end-to-end check.
- **Stack.** Go code is translated into Holt's operational semantics (extending Goose/Perennial/Grove); proofs are in Iris-style concurrent separation logic checked by Lean. External code is handled by verified reference implementations (8,758 lines of Go standing in for 61,889 unverified lines), compositional semantics extensions (e.g. a network model where any in-flight bytes may be received), or trusted axioms; agents get natural-language "skills" for writing specs, invariants and per-function proofs.
- **etcd results (Fig. 7).** SCWs for the Kubernetes storage layer, etcd KV/watch/lease/auth, Raft with crashing replicas and reconfiguration, the MVCC store, the WAL, and conformance of Raft traces to etcd's TLA+ model and Antithesis's model. The Raft proof exposed that after a reconfiguration to a single voter, the `IsSingleton` shortcut answers ReadIndex from the new leader's commit index before it has committed an entry in its term — a stale read; the fix was merged into etcd-io/raft.
- **Generality (Fig. 9).** hashicorp/raft plus seven research prototypes (CRAQ, VR, Rabia, EPaxos, QuePaxa, Gryff, SwiftPaxos) from one 319-line generic SCW template plus per-system adapters; re-proofs by an isolated agent (Claude Code with Opus 5.5) took 3.4–24.5 hours and 1.0B–6.5B tokens per prototype. An outside group with no verification experience used the public release to verify their own georeplicated transaction system and found recovery bugs.
- **Proof maintenance.** For 366 open etcd PRs, 155 touched covered code; the agent re-proved 143 (most within an hour, the largest in 8 hours), exposed bugs in 5 (confirmed with failing Go tests) plus one that did not compile, and gave up on 4 that changed an axiom's assumption.
- **What proofs forced.** Some changes were translation-only (naming embedded fields, replacing `uintptr` arithmetic with `unsafe.Add`/`unsafe.Slice` in bbolt); others fixed crash-recovery defects such as a missing directory fsync, and error paths that panicked.

## Caveats

Safety only, no liveness; guarantees cover only what the workload exercises (the paper's own example: Antithesis found a Raft durability bug the authors' first SCW missed because it persisted entries and commit index together). The trusted base includes the Go runtime, gRPC, the network model and 138 axioms for etcd. The proof sizes are enormous (~1M lines) and cost billions of tokens per system, so this is cheap in human time, not in compute. The evaluation is Go-only. The case-study repository named in the paper (github.com/mit-pdos/etcdgrove) returned 404 when I checked on 2026-12-11; the generic framework repo (mit-pdos/perennial) is public. This is a v1 preprint.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.15270
- PDF: https://arxiv.org/pdf/2612.15270
- Framework (Perennial, pinned commit cited in the paper): https://github.com/mit-pdos/perennial/tree/8386854bd9ee3a1b47b29c38dc12f0ce2d0ca55f
- Grove (DOI): https://doi.org/10.1145/3600006.3613172
