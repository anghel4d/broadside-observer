---
title: "Promptly Crashed: Systematic Crash Consistency Testing for LLM Agents"
authors:
  - "Kangqi Zhang"
  - "Wentao Ni"
  - "Hejia Zhang"
  - "Jishen Zhao"
  - "Jinghan Sun"
year: 2026
venue: "arXiv preprint, cs.OS, v1 (PDF stamp 11 Dec 2026; first announced in the Mon 14 Dec 2026 listing); Purdue University and UC San Diego"
arxiv: "2612.18011"
doi: null
source: "https://arxiv.org/abs/2612.18011"
version_reviewed: "arXiv v1 PDF read 2026-12-14: abstract, 1 (introduction, Table 1 myths vs findings, contributions), 2.1, the Figure 1 TUA-bench motivating example, the failure model and persistence-model paragraphs of 3, the 3.8 comparison with ALICE, CrashMonkey and ParaCrash, 4.1 (setup: benchmarks, models), the pattern table (ordering O1–O4, atomicity A1–A4) and 6 (conclusion). The per-model breakdowns in 4.3, the recovery-mechanism study in 4.4 and the multi-agent study in 4.5 were read only as summarised in Table 1 and the introduction"
topics:
  - "agent-harness-runtime"
  - "crash-consistency"
  - "agent-failure-localization"
  - "file-systems"
  - "coding-agents"
  - "checkpointing"
seed_rank: 2884
seed_batch: "frontier-2026-12-14"
reviewed: "2026-12-14"
pool: "agents"
relevance_score: 7
lineage: agent-harness-runtime
cites:
  - title: "All File Systems Are Not Created Equal: On the Complexity of Crafting Crash-Consistent Applications"
    url: "https://www.usenix.org/conference/osdi14/technical-sessions/presentation/pillai"
    year: 2014
    arxiv: null
    doi: null
  - title: "Finding Crash-Consistency Bugs with Bounded Black-Box Crash Testing"
    url: "https://www.usenix.org/conference/osdi18/presentation/mohan"
    year: 2018
    arxiv: null
    doi: null
  - title: "Pinpointing Crash-Consistency Bugs in the HPC I/O Stack: A Cross-Layer Approach"
    url: null
    year: 2021
    arxiv: null
    doi: null
  - title: "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"
    url: "https://arxiv.org/abs/2310.06770"
    year: 2024
    arxiv: "2310.06770"
    doi: null
  - title: "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
    url: null
    year: 2026
    arxiv: null
    doi: null
  - title: "Don't Let AI Agents YOLO Your Files: Information and Control in Agent-Native Filesystems"
    url: null
    year: 2026
    arxiv: null
    doi: null
see:
  - "084-swe-bench-can-language-models-resolve-real-world-github-issu"
---

# Promptly Crashed: Systematic Crash Consistency Testing for LLM Agents

## One-sentence takeaway

Coding and computer-use agents improvise a new file-update protocol for every task, and nobody hardens those protocols: PromptCrash maps each system call to the tool call that issued it, uses that to prioritise crash states that are permitted by the ext4 persistence model and likely to break the task, and judges outcomes statistically after re-running the agent; on 767 tasks it finds 185 crash consistency bugs in Claude Code and Codex, and shows that stronger models, atomic built-in editors and tool-boundary checkpoints do not make agents crash-safe.

## Why it matters here

Broadside's own agents, including this radar, are long-horizon file-system workloads. They edit cards, JSON registries and run logs through a mix of built-in editors, shell scripts and external tools, then commit. The paper's findings land directly on that practice: "the agent can resume from a checkpoint" is not a recovery story if the checkpoint split one logical update across tool calls, and `cp`, truncating writes and rename-before-fsync patterns are where the damage happens. In my reading, the practical rule for Broadside harnesses is to treat multi-file updates as transactions (write new files, fsync, rename, then commit), and to snapshot at logical-update boundaries rather than tool-call boundaries. The bridge is this card's reading; the paper studies benchmark tasks under Claude Code and Codex.

## Key ideas

- **Why classic checkers fail here.** ALICE, CrashMonkey and ParaCrash assume small deterministic workloads (CrashMonkey bounds tests to three system calls), while one agent trace reached 15.2M file-system operations. They also lack agent semantics. On the comparison set PromptCrash found 190 inconsistent states and all 23 bugs. CrashMonkey found 0, ALICE 6 with 447 false positives, and ParaCrash 8 with more than 1,200 false positives on harmless files.
- **Cross-layer tracing.** Tool-call start and end times are aligned with traced system calls (read/write, create/rename, fsync), so each crash state is attributed to a tool call. Crash states are generated under the persistence model, prioritising critical file categories and metadata operations. Because agents are non-deterministic, a bug counts only when task success after recovery drops in a statistically supported way, not just when a file ends up inconsistent.
- **Bug patterns.** Ordering violations (for example write(f) → rename(f, g) leaving g empty or partial) and atomicity violations across calls. The motivating TUA-bench case has four: an un-fsynced backup, LibreOffice fsyncing only after rename, a stale lock file, and `cp` truncating before writing.
- **Myths vs findings.** Making the agent's native edit tool atomic is not enough, because agents bypass it with scripts and shell commands. Stronger models can trigger more bugs (the study runs Claude Code with Opus, Sonnet and Haiku 5.5 and Codex with four GPT models) because their update workflows are more complex. Many inconsistencies are harmless, since a relaunched agent can regenerate non-critical files. Tool-boundary checkpoints can themselves be inconsistent, and resuming can mislead the agent into trusting corrupted files. Multi-agent coordination protocols amplify failures.
- **Scale and cost.** Terminal-Bench 2.0 and 4.0, TUA-Bench and SWE-bench Verified (767 tasks), 147 of the bugs from Claude Code, 18.8B tokens and about $3.3K at list API prices.

## Caveats

The failure model is ext4 ordered journaling plus process crashes in containers with cold-restart recovery. Other file systems, and agents running against remote services rather than local files, are outside it. A "bug" is defined by a benchmark test-suite outcome after recovery, so severity outside benchmarks is not measured. The model-sensitivity comparison mixes harnesses (Claude Code vs Codex) and models. No code URL appears in the paper. This card read the introduction, setup, comparison and pattern tables closely; the per-model, recovery-mechanism and multi-agent numbers are summarised from Table 1 and the introduction.

## Links

- arXiv: https://arxiv.org/abs/2612.18011
- PDF: https://arxiv.org/pdf/2612.18011
