---
title: "Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents"
authors:
  - "Xinjian Yi"
  - "Rui Qian"
  - "Xutao Mao"
  - "Yingbo Zhou"
  - "Boxue Yang"
  - "Junming Liu"
  - "Jiulin Cai"
  - "Zhisheng Chen"
  - "Jingyu Sun"
  - "Yu Li"
  - "Yuhe Wu"
year: 2026
venue: "arXiv preprint (cs.AI)"
arxiv: "2611.36802"
doi: null
source: "https://arxiv.org/abs/2611.36802"
version_reviewed: "v1 (27 Nov 2026), arXiv HTML: abstract, introduction, related work, coverage bound and experimental setup read; appendices skimmed"
topics:
  - "continual-agent-skills"
  - "autoresearch-experiment-selection"
  - "skill-regression-testing"
  - "capability-erosion"
seed_rank: 2757
seed_batch: "frontier-2026-11-30"
reviewed: "2026-11-30"
pool: "agents"
relevance_score: 9
cites:
  - title: "Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents"
    url: "https://arxiv.org/abs/2611.36802"
    year: 2026
    arxiv: "2611.36802"
    doi: null
  - title: "Do Self-Evolving Agents Forget? Capability Degradation and Preservation in Lifelong LLM Agent Adaptation"
    url: "https://arxiv.org/abs/2605.09315"
    year: 2026
    arxiv: "2605.09315"
    doi: null
  - title: "LifelongAgentBench: Evaluating LLM Agents as Lifelong Learners"
    url: "https://arxiv.org/abs/2505.11942"
    year: 2025
    arxiv: "2505.11942"
    doi: null
  - title: "CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification"
    url: "https://arxiv.org/abs/2604.01687"
    year: 2026
    arxiv: "2604.01687"
    doi: null
  - title: "Reinforcement Learning for Self-Improving Agent with Skill Library (SkillRL)"
    url: "https://arxiv.org/abs/2512.17102"
    year: 2025
    arxiv: "2512.17102"
    doi: null
  - title: "Beyond Accuracy: Behavioral Testing of NLP Models with CheckList"
    url: "https://doi.org/10.18653/v1/2020.acl-main.442"
    year: 2020
    arxiv: null
    doi: "10.18653/v1/2020.acl-main.442"
---

# Self-Regression-Test: Persistent Behavioral Contracts for Skill-Evolving Agents

## One-sentence takeaway

Give every evolving skill its own versioned regression suite, made of outcome, trace, and negative predicates synthesized once from that skill's past successful and failed trajectories, and gate each proposed rewrite through it (commit, bounded repair, or rollback). Across four skill-evolution operators and three lifelong benchmarks, this raised retained accuracy by 8.3–11.4 points at a 0.8–1.5-point adaptation cost and about 14% overhead.

## Why it matters here

This is the continual-skills problem in its software-engineering form: a rewrite that helps the current task silently breaks a behavior that older tasks still rely on. SRT separates *proposal* (any upstream evolution operator) from *admission* (a persistent test suite owned by the skill), and never touches policy weights. That is the same split Broadside would want for a practice or rehearsal loop: let the loop propose freely and let durable, history-derived contracts decide what lands. The 2×2 result is the useful part. At equal verifier budget, *persisting* tests across versions beats regenerating them each time, and tests frozen during repair admit far fewer regressions than tests conditioned on the candidate. Related in-library context: 2723 and 2724 (skill lift and composition); this bridge is the card's reading.

## Key ideas

- **Typed predicates with severity.** A synthesizer turns a skill's trajectories into outcome, trace, and negative predicates, each with a severity label. They run deterministically on cached inputs. Semantic outcome checks use a five-vote LLM-judge ensemble, whose error is measured on an independent audit rather than assumed away.
- **Controller actions.** Passing candidates are committed, severe failures are rolled back, and recoverable failures return targeted feedback to a bounded repair loop. The suite is refreshed periodically as usage drifts.
- **Results.** Upstream operators: EvoSkill/CoEvoSkills, SkillRL, SkillOS and ALITA-G/SkillFoundry. Benchmarks: Lifelong AgentBench, SealQA and OfficeQA Pro, under the lifelong protocol of Yu et al. (2026). Paired confidence intervals exclude zero in all twelve operator×benchmark cells. The default policy is GPT-5.1 and the default synthesizer is Claude Opus 4.7.
- **Attribution.** Persistence lowers erosion by 1.6 points relative to regenerating tests with the same repair loop at equal verifier budget. A suite frozen during repair admits 9% regressing versions, against 24% for tests conditioned on the candidate.
- **Audit and generalization.** An independent 600-update audit reaches F1 0.90 (0.85 on 150 naturally proposed updates). Hidden paraphrases pass at 90.3%, against 71.0% for snapshot exact match.
- **Coverage accounting.** A proposition allocates erosion between covered and uncovered tasks, with estimated coverage of 0.71–0.89. The authors read it strictly as an accounting identity, not a correctness guarantee.

## Caveats

The guarantee is scoped by the authors themselves. It certifies preserved behavior only on inputs that the predicates deterministically cover, LLM-judge errors are audited empirically rather than bounded, and per-skill contracts do not compose across simultaneous multi-skill refactorings. All numbers come from the authors' own runs with one default policy and synthesizer. SRT gates which skill version future tasks retrieve; it cannot undo an action already taken inside a trace. No code link was found on the abstract page at review time.

## Links

- arXiv abstract: https://arxiv.org/abs/2611.36802
- PDF: https://arxiv.org/pdf/2611.36802
- HTML: https://arxiv.org/html/2611.36802
