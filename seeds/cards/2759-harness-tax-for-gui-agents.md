---
title: "Harness Tax for GUI Agents"
authors:
  - "Ji Zhao"
  - "Taiqiang Wu"
  - "Xinlei Yu"
  - "Caoyuan Ma"
  - "Haiyuan Wan"
  - "Wenzheng Chang"
  - "Hongyang Li"
  - "Shuai Dong"
  - "Wenpu Liu"
  - "Jinghao Zhang"
  - "Zheming Liang"
  - "Yuqi Xu"
  - "Ziyue Wang"
  - "Haowen Hou"
  - "Dianyi Wang"
  - "Jun Yu"
  - "Yufei Gu"
  - "Zeke Xie"
  - "Ngai Wong"
  - "Xuehui Wang"
  - "Yongfu Zhu"
  - "Jiaqi Wang"
  - "Wenqi Shao"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2611.36377"
doi: null
source: "https://arxiv.org/abs/2611.36377"
version_reviewed: "v1 (26 Nov 2026), arXiv HTML: sections 1–6 read, appendices not read"
topics:
  - "agent-failure-localization"
  - "model-vs-harness"
  - "harness-engineering"
  - "gui-agents"
  - "agent-evaluation"
seed_rank: 2759
seed_batch: "frontier-2026-11-30"
reviewed: "2026-11-30"
pool: "agents"
relevance_score: 8
cites:
  - title: "Harness Tax for GUI Agents"
    url: "https://arxiv.org/abs/2611.36377"
    year: 2026
    arxiv: "2611.36377"
    doi: null
  - title: "OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments"
    url: "https://arxiv.org/abs/2404.07972"
    year: 2024
    arxiv: "2404.07972"
    doi: null
  - title: "OSWorld2.0: Benchmarking Computer Use Agents on Long-Horizon Real-World Tasks"
    url: "https://arxiv.org/abs/2606.29537"
    year: 2026
    arxiv: "2606.29537"
    doi: null
  - title: "Evolving Agent Interfaces (Agent S4)"
    url: "https://arxiv.org/abs/2610.28601"
    year: 2026
    arxiv: "2610.28601"
    doi: null
  - title: "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
    url: "https://arxiv.org/abs/2405.15793"
    year: 2024
    arxiv: "2405.15793"
    doi: null
  - title: "ReAct: Synergizing Reasoning and Acting in Language Models"
    url: "https://arxiv.org/abs/2210.03629"
    year: 2022
    arxiv: "2210.03629"
    doi: null
  - title: "Reflexion: Language Agents with Verbal Reinforcement Learning"
    url: "https://arxiv.org/abs/2303.11366"
    year: 2023
    arxiv: "2303.11366"
    doi: null
see:
  - "192-osworld-benchmarking-multimodal-agents-for-open-ended-tasks-"
  - "2385-evolving-agent-interfaces-agent-s4"
  - "001-swe-agent-agent-computer-interfaces-enable-automated-softwar"
  - "007-react-synergizing-reasoning-and-acting-in-language-models"
  - "081-reflexion-language-agents-with-verbal-reinforcement-learning"
---

# Harness Tax for GUI Agents

## One-sentence takeaway

With the model and 55 OSWorld tasks held fixed, changing only the GUI agent's action interface moves scores by more than 50 points, in opposite directions for different models. Qwen3.8 Flash Next drops from 81.64 to 28.90 when switched from a unified-schema API to a primitive API, while Kimi K3 goes the other way (87.66 vs 32.72), so the ranking flips. A score from one harness describes a model–harness pair, not a model.

## Why it matters here

This is a direct, controlled measurement for the model-versus-harness topic. The paper factors the harness into action interface, output protocol, text-history retention, screenshot budget and input resolution, and finds the action interface is the biggest lever for six of eight models. For Broadside, it argues for reporting agent results across a harness grid, or at least naming the harness, before attributing a failure to the model. It also offers a ready summary metric (the Harness Index) that penalizes cross-harness variance. The history result matters for context compaction too: replacing full histories with operation briefs hurt every model. These bridges are this card's reading.

## Key ideas

- **Harness² grid.** 3 action interfaces × 3 output protocols × history representations (full records, recent turns with briefs of earlier steps, or briefs only) × screenshot budgets of 1, 5 or 10 × input resolution, giving 126 valid configurations. Eight open-weight and closed models are run on all of them, and the OSWorld evaluation function scores the final desktop state.
- **Harness Index.** HI = 100 − √((100−μ)² + σ²) over the 126 configurations, per task. It equals c when every harness scores c, and at a fixed mean, more dispersion lowers it.
- **Interface dependence.** Averaged over 18 matched one-screenshot settings, moving from the unified-schema API to the primitive API raises Kimi K3 by 38.52 points and lowers Qwen3.8 Flash Next by 34.48. The output protocol is not a minor factor either: for Kimi K3, changing it moves the mean score by 21.24 points on average. For Qwen3.8 Flash Next, switching from native calls to Python blocks costs 2.10 points under the unified-schema API but gains 14.52 under the primitive API.
- **History and vision.** Operation briefs instead of full histories (one screenshot) cost 6.66 points (Qwen3.5 397B) to 24.47 (DeepSeek v4.1 Flash). For Qwen3.8 Flash Next, more screenshots help non-monotonically: 76.85 at one, 84.92 at three, and a plateau around 82.5 at four to ten.
- **Mitigations.** Validation feedback (up to three attempts on format errors) recovers most format errors. SFT of Qwen3.8 27B on about 300K step-level samples, about 10% spanning several harnesses, raises the mean from 63.19 to 68.30 and HI from 42.78 to 46.86, with a higher mean under every component setting.

## Caveats

The headline reversal comes from an "exploratory comparison" on 55 selected OSWorld tasks. The SFT result is one model evaluated on the same 55 tasks and 126 configurations, so generalization to unseen harnesses is explicitly future work. At review time, the HTML header's project and code links were placeholders (example.com, a bare github.com), so no artifact could be checked. Model names are as the paper reports them. This is desktop GUI only; tool-API and coding harnesses are not tested.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.36377
- PDF: https://arxiv.org/pdf/2611.36377
- HTML: https://arxiv.org/html/2611.36377
