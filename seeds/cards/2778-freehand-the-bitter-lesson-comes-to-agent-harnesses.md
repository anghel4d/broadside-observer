---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
authors:
  - "Zezi Zeng"
  - "Yuke Zhao"
  - "Muzhao Tian"
  - "Yifan Yang"
  - "Qi Dai"
  - "Bei Liu"
  - "Kai Qiu"
  - "Bohan Zhuang"
  - "Jihua Zhu"
  - "Chong Luo"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2612.02442"
doi: null
source: "https://arxiv.org/abs/2612.02442"
version_reviewed: "v1 (1 Dec 2026), arXiv HTML read (design, setup, main results, crutch-to-cage ablation, cost-accounting note)"
topics:
  - "model-vs-harness"
  - "agent-failure-localization"
  - "agent-harness-design"
  - "context-self-management"
  - "coding-agents"
seed_rank: 2778
seed_batch: "frontier-2026-12-02"
reviewed: "2026-12-02"
pool: "agents"
relevance_score: 9
lineage: agent-harness-runtime
cites:
  - title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
    url: "https://arxiv.org/abs/2612.02442"
    year: 2026
    arxiv: "2612.02442"
    doi: null
  - title: "Meta-Harness: End-to-End Optimization of Model Harnesses"
    url: "https://arxiv.org/abs/2603.28052"
    year: 2026
    arxiv: "2603.28052"
    doi: null
  - title: "Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses"
    url: "https://arxiv.org/abs/2604.25850"
    year: 2026
    arxiv: "2604.25850"
    doi: null
  - title: "Mid-Harness: Scaling Actions Between Model and Harness for Terminal Agents"
    url: "https://arxiv.org/abs/2609.39982"
    year: 2026
    arxiv: "2609.39982"
    doi: null
  - title: "Hidden in Plain Sight: An Empirical Study about the Instruction Stacks of Coding Agents"
    url: "https://arxiv.org/abs/2610.37332"
    year: 2026
    arxiv: "2610.37332"
    doi: null
  - title: "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
    url: "https://arxiv.org/abs/2601.11868"
    year: 2026
    arxiv: "2601.11868"
    doi: null
  - title: "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
    url: "https://arxiv.org/abs/2405.15793"
    year: 2024
    arxiv: "2405.15793"
    doi: null
  - title: "ReAct: Synergizing Reasoning and Acting in Language Models"
    url: "https://arxiv.org/abs/2210.03629"
    year: 2023
    arxiv: "2210.03629"
    doi: null
  - title: "OpenHands: An Open Platform for AI Software Developers as Generalist Agents"
    url: "https://arxiv.org/abs/2407.16741"
    year: 2025
    arxiv: "2407.16741"
    doi: null
see:
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
  - "007-react-synergizing-reasoning-and-acting-in-language-models"
  - "193-openhands-an-open-platform-for-ai-software-developers-as-gen"
---

# Freehand: The Bitter Lesson Comes to Agent Harnesses

## One-sentence takeaway

A harness that gives the model only a bash tool, a mutable `transcript.json` it can edit as its own memory, and a one-line cost/context meter beats every frontier model's first-party harness (Codex, Claude Code, Gemini CLI) in all 11 settings by 5.1 points on average at about 49% lower cost, yet loses by 5–7 points on lower-tier models, so harness presets flip from crutch to cage as models strengthen.

## Why it matters here

This is the sharpest model-vs-harness result of the week, and it is a *capability-conditional* one: the same DeepSeek Harness build that helps DeepSeek V4.1 Flash by 5.1 points trails Freehand by 4.4–6.0 points on GPT-6-astra and Claude Opus 5.5. For Broadside's harness design it argues that workflow prompts, specialised tool suites and threshold compaction should be *removable per model tier*, not hard-wired, and that context management can be handed to the model when it gets explicit resource feedback. Read it next to 2777 (model carries most variance where models and scaffolds cross), 2759 (Harness Tax for GUI agents, where action interfaces swing scores) and 1536 (harness anatomy); together they say harness effects are real, model-dependent and badly measured by leaderboards. These bridges are this card's reading.

## Key ideas

- **Three presets audited (A1–A3).** Task-solving guidance in prompts, specialised action/observation interfaces, and threshold-driven context management; a nine-harness mechanism audit is in the appendix.
- **Freehand's one rule.** A ~200-word descriptive prompt ("Nothing else is decided for you"), a single `bash(command, timeout_s?)` tool, and the live conversation exposed as an editable JSON file in the provider's native schema; the model can prune, condense, or even insert base64 screenshots as image blocks. A status footer reports turn index, active context size, cumulative tokens and cost, and elapsed time.
- **Setup.** GPT-6-astra and Claude Opus 5.5 on Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1 and AutomationBench, plus Gemini 4 Carbon on Terminal-Bench 4: 11 settings, 191 evaluation rounds, identical containers and official verifiers, harnesses pinned to latest defaults. Baselines also include OpenCode, Pi, DeepSeek Harness and mini-swe-agent.
- **Results.** Against first-party harnesses: +5.1 pp macro-average (95% CI +3.3 to +7.0) and −49.2% mean per-task cost (CI 41.5–54.9%); the other harnesses take 17–62% longer in a controlled side-by-side rerun.
- **Crutch to cage.** On Terminal-Bench 4, first-party harnesses win on lower-tier models (Codex +5.7 on GPT-6 Sol, Claude Code +6.7 on Sonnet 5.5, DeepSeek Harness +5.1 on V4.1 Flash), and Freehand wins on the frontier tier (+2.5 GPT-6-astra, +7.0 Opus 5.5, +7.6 vs Gemini CLI on Gemini 4 Carbon).

## Caveats

The authors built Freehand and ran all comparisons; first-party harnesses were run at default settings, which may not be their best configurations. Some baseline runs had incomplete harness-reported usage, which the authors say understates baseline cost (so cost savings are conservative, but the numbers are not fully symmetric). Gains are averages over 2–5 rounds per benchmark and differ a lot by setting; Freehand-like freedom also raises safety and sandboxing questions (raw shell plus self-edited memory) that the paper does not evaluate. Model names are the versions the paper reports. I read the main text and the significance/ablation sections, not every appendix table.

## Links

- arXiv abstract: https://arxiv.org/abs/2612.02442
- PDF: https://arxiv.org/pdf/2612.02442
- Code: https://github.com/microsoft/FreeHand
