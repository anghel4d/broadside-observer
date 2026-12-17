---
title: "mcrs: How a tick runs in parallel (Jacobi entity pass, sharded domains and thread-count-invariant determinism on Bevy ECS)"
authors:
  - "mcrs contributors (PfauLabs)"
year: 2026
venue: "mcrs documentation (mc.rs/docs, concept page verified against commit 1cf84286c, 2026-11-30) and design notes docs/physics-architecture.md and docs/minecraft-bevy-sharding-architecture.md in github.com/PfauLabs/mcrs (Apache-2.0)"
arxiv: null
doi: null
source: "https://mc.rs/docs/en/concepts/parallel-tick/"
version_reviewed: "concept pages 'Why mcrs' and 'How a tick runs in parallel' as fetched 2026-12-17; design notes physics-architecture.md (§0–3) and minecraft-bevy-sharding-architecture.md (§3, 9, 12–16, 18) from main on 2026-12-17"
topics:
  - "ecs-data-oriented"
  - "parallel-simulation-tick"
  - "determinism"
  - "jacobi-update"
  - "spatial-hashing"
  - "sharding"
  - "rts-simulation"
seed_rank: 2907
seed_batch: "craft-2026-12-17"
reviewed: "2026-12-17"
pool: "engines"
relevance_score: 7
lineage: ecs-data-oriented
cites:
  - title: "Bevy ECS (scheduler and system parallelism)"
    url: "https://bevyengine.org/learn/quick-start/getting-started/ecs/"
    year: 2026
    arxiv: null
    doi: null
  - title: "mcrs design note: Entity simulation and movement checks (physics-architecture.md)"
    url: "https://github.com/PfauLabs/mcrs/blob/main/docs/physics-architecture.md"
    year: 2026
    arxiv: null
    doi: null
  - title: "mcrs design note: Minecraft server architecture context (minecraft-bevy-sharding-architecture.md)"
    url: "https://github.com/PfauLabs/mcrs/blob/main/docs/minecraft-bevy-sharding-architecture.md"
    year: 2026
    arxiv: null
    doi: null
see:
  - "316-bevy-ecs-getting-started-design"
---

# mcrs: How a tick runs in parallel (Jacobi entity pass, sharded domains and thread-count-invariant determinism on Bevy ECS)

## One-sentence takeaway

mcrs, a clean-room Minecraft server on Bevy ECS, gets a parallel and deterministic tick by freezing what other entities may read: a body grid from the previous tick plus block states. Each entity is stepped as a Jacobi parallel map that writes only its own components and appends deferred effects. Those effects are applied serially in a stable key order. Coupled domains such as block updates and redstone run as shards that are pure step kernels, exchanging sorted messages at sync points. A test that hashes world state per tick fails at the first tick where 1 thread and N threads diverge.

## Why it matters here

GRID COMMAND needs exactly this: thousands of units stepped on all cores, with lockstep-grade determinism (cards 016, 027, 2826) that does not depend on thread count. Those cards cover the network contract. This is the in-engine recipe, written as numbered design decisions with costs. The most reusable parts:

- The explicit trade-off table (§3.3). Jacobi over a frozen grid costs nothing to partition and its largest serial unit is one mount tree. Interaction islands cost about 40 core-ms to partition at 1M entities, and in dense areas they percolate into a single island: 50k × 0.75 µs = 37 ms on one core.
- Three named determinism tiers: exact, scheduler-independent and free.
- Ordering by stable keys (target key, writer key, write tick, sequence), never by thread arrival.
- An AI pass in which intents issued at T apply at T+1 and every mob writes only itself.

Mapping this onto GRID COMMAND units and Anoptic is my reading, not the project's.

## Key ideas

- **Frozen state F_T.** Block states at the end of T−1, the body grid (box plus push fields per collidable, sorted by 4×4-block bucket and then by UUID, so a query merges sorted runs without sorting), a position table, and the world border. One entity's tick is `state'_e, effects_e = tick(state_e, steering_e, F_T)`. Only the 48-byte public body is double-buffered, because only that part is read by others, and the grid has a single owner system that updates dirty tiles before the pass.
- **Cost of Jacobi.** Pushes computed from F_T lag one tick, so a dense crowd needs the push applied at the start of T before travel, as in the reference. The project accepts the semantic deviations and records them, rather than paying for interaction islands.
- **Determinism tiers.** *Exact* (equal to vanilla) covers world generation, player-movement arithmetic and anything rolled from the saved seed. *Scheduler-independent* (same inputs give the same tick on any thread order) covers everything else. *Free* is for work that shares no written data. Random streams are keyed by (world seed, UUID, tick, part), so no shared RNG exists.
- **Kernels and drivers.** Each domain is a plain Rust kernel: `step(shard state, world view, inbound messages, ordering policy) -> writes + outbound messages`. Ordering policy and shard layout are inputs. A driver delivers cross-shard messages in stable sorted order at sync points. Shards merge when a dependency appears and split lazily on a tick or work budget, never on wall-clock time. Parallel safety is reasoned from reads, writes, events and causal edges, not from distance or chunk boundaries.
- **Activity masks and work proportional to change.** Per-section masks for entities, redstone, fluids, lighting and scheduled ticks act as an index, so inactive sections cost nothing to skip. Resting entities skip the full physics step until a hit, an attribute change or a nearby block change wakes them.
- **Tested invariance.** `tick_determinism.rs` runs a two-cell world for 46 ticks (60 in the full profile), inline versus threaded, hashing section, light, block-entity and player state every tick. A `state_hash` example with 50,000 walkers and 50,000 items on 32×32 tiles prints the same hash at 1 and 8 threads. A repository ECS lint driver checks rules such as avoiding exclusive systems, per-tick allocations and frequently changing markers.

## Caveats

This is project documentation for a work in progress, not a paper. The authors say the determinism checks "do not prove that every subsystem is identical across architectures". Redstone does not exist yet, block-simulation shards are partial (#160), multi-node is a goal (#181), and idle-tick cost and per-section memory are explicitly unmeasured (#320, #324). The `state_hash` example "makes no claim about speed" and needs nightly. I found no wall-clock performance numbers beyond the design note's per-entity estimates (e.g. ~7 ms for the pass at 1M entities on 32 cores), which are planning figures, not measurements. The code is Rust/Bevy; Anoptic would port the pattern, not the crates.

## Links

- Concept page: https://mc.rs/docs/en/concepts/parallel-tick/
- Design rationale ("Why mcrs"): https://mc.rs/docs/en/start/philosophy/
- Physics design note: https://github.com/PfauLabs/mcrs/blob/main/docs/physics-architecture.md
- Sharding design note: https://github.com/PfauLabs/mcrs/blob/main/docs/minecraft-bevy-sharding-architecture.md
- Repository: https://github.com/PfauLabs/mcrs
