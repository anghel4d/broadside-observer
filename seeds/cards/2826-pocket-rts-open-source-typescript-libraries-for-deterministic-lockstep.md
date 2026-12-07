---
title: "Pocket RTS: open-source TypeScript libraries for deterministic lockstep RTS (determinism, lockstep, grid flow fields and marches)"
authors:
  - "baijunjie (Pocket RTS)"
year: 2026
venue: "GitHub baijunjie/pocketrts (repository created 29 Nov 2026; last push 4 Dec 2026); npm @pocketrts/* (grid 0.8.0, MIT per npm metadata)"
arxiv: null
doi: null
source: "https://github.com/baijunjie/pocketrts"
version_reviewed: "web 2026-12-07 (READMEs of determinism, lockstep, grid, sync; packages/grid/src/flowfield.ts header)"
topics:
  - "rts"
  - "deterministic-simulation"
  - "lockstep"
  - "cross-engine-float-determinism"
  - "flow-fields"
  - "formations"
  - "fog-of-war"
  - "state-checksums"
seed_rank: 2826
seed_batch: "craft-2026-12-07"
reviewed: "2026-12-07"
pool: "game-ai"
relevance_score: 6
lineage: game-networking
cites:
  - title: "Deterministic Lockstep (Gaffer On Games)"
    url: "https://gafferongames.com/post/deterministic_lockstep/"
    year: 2014
    arxiv: null
    doi: null
  - title: "fdlibm (Freely Distributable LIBM)"
    url: "https://www.netlib.org/fdlibm/"
    year: null
    arxiv: null
    doi: null
see:
  - "016-deterministic-lockstep"
  - "2695-devlog-10-a-replay-is-just-orders-and-a-seed-then-a-soldier-takes-a-step"
  - "1433-crowd-pathfinding-and-steering-using-flow-field-tiles"
  - "279-understanding-goal-based-vector-field-flow-field-pathfinding"
  - "198-fix-your-timestep"
---

# Pocket RTS: open-source TypeScript libraries for deterministic lockstep RTS (determinism, lockstep, grid flow fields and marches)

## One-sentence takeaway

Pocket RTS publishes the multiplayer and simulation stack behind its browser RTS games as small, dependency-free TypeScript packages. They include `determinism` (fdlibm-style math that is bit-identical across JavaScript engines, a math fingerprint, seeded RNG, state hashing, and a source linter that flags nondeterministic calls), `lockstep` (a host-ordered turn scheduler with checksum desync drops and host migration), and `grid` (flow fields whose search budget is counted in heap pops rather than milliseconds, so every peer finishes a field on the same step, plus bounded A*, fog of war per side, formations and an elastic column-march system).

## Why it matters here

GRID COMMAND needs exactly this stack, and the useful part is the set of explicit rules, not the TypeScript. (1) **Budgets in work units, not time.** "The budget is a node count, not a time, so every peer finishes a field on the same step". Any amortised search or rule evaluation inside a lockstep simulation (ano standing rules included) has to follow that rule. (2) **Engine math is the hidden desync.** IEEE 754 fixes `+ − × ÷` and `sqrt` but not `sin`, `exp` or `pow`. Their answer is fdlibm algorithms built only from exactly-rounded operations, plus a fingerprint shown on a diagnostics page. The same issue applies to C23 `libm` across compilers and platforms. (3) **A linter for the simulation boundary.** `findNondeterminism` flags engine-dependent `Math` calls, `**` with an exponent other than 2, aliasing `Math`, `Math.random`/`crypto`, and `Date`/`performance.now`. A similar check fits ano's effect system and Anoptic's simulation code. (4) **Desync policy.** Peers whose checksum differs are dropped, never resynchronised, and the docs state the costs plainly: the match runs at the slowest device's pace, there is no mid-match join, and a dropped peer is out for good.

## Key ideas

- **Packages.** `net` (WebRTC rooms, join by code, host-authoritative lobby state), `lockstep`, `determinism`, `grid`, `units` (selection and control groups that keep orders away from new units reusing a slot), `input`, `sync` (authoritative simulation in a Web Worker, with a read-only main-thread replica fed by delta snapshots of declared fields in transferable buffers), and `three` (many animated units in a few draw calls). Most have playable demos.
- **Lockstep defaults.** `turnMs` 100 and `lead` 2, so commands run about 0.2 s after they are issued. `keepTurns` 600 for resending during host migration, checksums every `checkTurns` = 10 turns, and `migrateMs` 5000. Members resend unconfirmed commands after a migration, and the host deduplicates by sequence number. A peer that becomes host but hears from nobody within `migrateMs` drops itself as `isolated`, since it "cannot tell 'everyone else left at once' from 'I am cut off'". `dropCommands` lets the host insert system commands, such as handing a dropped side to the AI, into the turn that announces the drop, exactly once on every peer.
- **Determinism kit.** `dmath` is within 1 ulp of the engine's `Math` (2 for `tan` and `hypot`), with ECMAScript special values. It also has a mulberry32 RNG, value and fractal noise, a murmur3 `Hasher`, a `StateHasher` that walks a state graph in iteration order, and a LEB128/float32 command codec.
- **Flow fields.** Each goal gets a Dijkstra field shared by every unit heading there. Costs are in tenths (10 is ordinary ground, 0 impassable), and a diagonal step costs ⌊cost × 1.4142⌋. The outer ring must be impassable, so searches skip bounds checks. The default budget is 22,000 heap pops per `maintain` call (the source comment says about 1–2 ms). Unreached cells read `DIR_NONE`, and units head straight for the goal until the field fills in. After `invalidate()`, fields still in use are recomputed in the background and swapped in whole, and unused fields are evicted.
- **Formations and marches.** A line formation is built from rank classes, with an optional taper for a wedge, and keeps units' lateral order so paths do not cross. The march system carries a probe ahead of the front rank, a trail, and rank widths fitted to the cross-sections of passages.

## Caveats

This is a single-author project created on 29 Nov 2026, with 0 GitHub stars when fetched and no licence detected by GitHub (npm metadata says MIT). There are no benchmarks and no write-up beyond the READMEs, and I read only the documentation and one source header, not the implementations. Browser and TypeScript specifics (Web Workers, WebRTC, transferable buffers) do not carry over to a C23 engine. Only the rules above transfer, and that transfer is my inference. Cards 016 and 2695 already cover the lockstep principles; the new material here is the concrete defaults, the determinism linter, and the node-budgeted flow fields.

## Links

- Repository: https://github.com/baijunjie/pocketrts
- determinism README: https://github.com/baijunjie/pocketrts/blob/main/packages/determinism/README.md
- lockstep README: https://github.com/baijunjie/pocketrts/blob/main/packages/lockstep/README.md
- grid README: https://github.com/baijunjie/pocketrts/blob/main/packages/grid/README.md
- Flow-field source: https://github.com/baijunjie/pocketrts/blob/main/packages/grid/src/flowfield.ts
- npm @pocketrts/grid: https://www.npmjs.com/package/@pocketrts/grid
- Demos: https://pocketrts.com/packages/
