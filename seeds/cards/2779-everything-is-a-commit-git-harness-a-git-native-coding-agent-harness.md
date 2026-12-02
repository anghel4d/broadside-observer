---
title: "Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness"
authors:
  - "Hejian Sang"
year: 2026
venue: "arXiv technical report (cs.SE)"
arxiv: "2611.40368"
doi: null
source: "https://arxiv.org/abs/2611.40368"
version_reviewed: "v1 (30 Nov 2026), arXiv HTML read (architecture, memory/skills gates, prompt-cache section, limitations)"
topics:
  - "agent-harness-design"
  - "agent-tokenization-and-caching"
  - "provenance-first-agent-memory"
  - "context-compaction"
  - "model-vs-harness"
  - "coding-agents"
seed_rank: 2779
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 9
lineage: agent-harness-runtime
cites:
  - title: "Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness"
    url: "https://arxiv.org/abs/2611.40368"
    year: 2026
    arxiv: "2611.40368"
    doi: null
  - title: "Harness Engineering: Anatomy, Architecture, and Evolution of Coding Agents -- A Source-Code Study of Eleven Systems"
    url: "https://arxiv.org/abs/2609.00006"
    year: 2026
    arxiv: "2609.00006"
    doi: null
  - title: "EvoGit: Decentralized Code Evolution via Git-Based Multi-Agent Collaboration"
    url: "https://arxiv.org/abs/2506.02049"
    year: 2025
    arxiv: "2506.02049"
    doi: null
  - title: "Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models"
    url: "https://arxiv.org/abs/2510.04618"
    year: 2026
    arxiv: "2510.04618"
    doi: null
  - title: "Stop Comparing LLM Agents Without Disclosing the Harness"
    url: "https://arxiv.org/abs/2605.23950"
    year: 2026
    arxiv: "2605.23950"
    doi: null
  - title: "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
    url: "https://arxiv.org/abs/2405.15793"
    year: 2024
    arxiv: "2405.15793"
    doi: null
  - title: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents"
    url: "https://arxiv.org/abs/2407.16741"
    year: 2025
    arxiv: "2407.16741"
    doi: null
  - title: "The OpenHands Software Agent SDK: A Composable and Extensible Foundation for Production Agents"
    url: "https://arxiv.org/abs/2511.03690"
    year: 2025
    arxiv: "2511.03690"
    doi: null
see:
  - "1536-harness-engineering-anatomy-architecture-and-evolution-of-coding-agent"
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
  - "193-openhands-an-open-platform-for-ai-software-developers-as-gen"
  - "180-the-openhands-software-agent-sdk-a-composable-and-extensible"
---

# Everything Is a Commit: git-harness, a Git-Native Coding Agent Harness

## One-sentence takeaway

Storing every turn, workspace snapshot, offloaded tool output, subagent branch, memory entry and skill as immutable Git objects in an isolated namespace gives a coding-agent harness atomic conversation-and-code rewind, byte-identical append-only prompt prefixes (KV-cache friendly), exact recall of compacted history and one-file forensic bundles, at 0.55% median Git overhead and parity with Pi on Terminal-Bench v2.1 (79/89 vs 76/89, p = 0.549) with 16% lower mean API cost.

## Why it matters here

It ties three Broadside threads into one data structure. **Caching:** first-parent projection keeps the prompt a byte-identical prefix of the next prompt on every non-compacting step, so the harness never invalidates a provider prefix cache by rewriting history (actual hits still depend on provider TTL/eviction). **Provenance-first memory:** memory and versioned skills live on orphan branches behind deterministic pre-commit gates (secrets, malformed frontmatter, oversized files), and each accepted memory commit carries a second-parent link back to the session commit that produced it; compacted history stays exactly recoverable through a disposable, rebuildable SQLite FTS5 index. **Model vs harness:** 240 cross-harness trials over four frontier models show where harness designs differ in cost, latency and failure modes. It is a concrete blueprint for the "append-only log + derived indices" design Broadside favours; compare 2758 (tool-schema cache eviction) and 2756 (provenance-gated memory). These bridges are this card's reading.

## Key ideas

- **State→Git mapping.** Blobs hold oversized tool outputs (the prompt gets a preview and pointer); private shadow-index trees snapshot the workspace each mutating turn without touching the user's index or branches; commits/refs hold sessions, subagents, memory and skills; second parents link compacted or delegated history; Git notes hold verification verdicts.
- **Append-only prefixes.** Prompt projection walks `git rev-list --first-parent` back to the nearest compaction anchor, so forward turns only append, given a fixed system prompt, tool schema and offload previews.
- **Runtime.** Four core tools (read, write, edit, bash) with wave-parallel execution (read-only calls concurrent with deterministic ordering, mutating calls serialised), an optional persistent Python REPL, a streaming watchdog, and boundary-only subagent merges (squash-merge DAGs).
- **Operational lessons.** Decouple the step budget from a final tool-disabled synthesis call; never drop archived or rewound branches from cold search.
- **Measured.** Terminal-Bench v2.1: 79/89 vs Pi 76/89, 68.5 s vs 72.9 s median duration, mean cost $0.238 vs $0.282 (median $0.150 vs $0.141), valid forensic bundles on all 89 runs; up to 14/15 on Opus 5.5 in the cross-harness slice with zero Anthropic timeouts.

## Caveats

Single-author technical report. All Terminal-Bench runs are single-seed, so the small accuracy differences are underpowered, and the Anthropic git-harness cells are a second runtime pass on the same benchmark, not a held-out suite. Anthropic dollar figures use unit rates inferred from Claude Code's usage ledger. Boundary-only subagent merges give up mid-flight peer steering, and the memory-promotion gates are unit-tested, not tested against an adversarial memory-poisoning benchmark (all per the paper's limitations). Cache-friendliness is a design property; the paper notes cache hits remain provider-controlled and does not isolate a cache-hit gain.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.40368
- PDF: https://arxiv.org/pdf/2611.40368
- Code: https://github.com/HJSang/git-harness
