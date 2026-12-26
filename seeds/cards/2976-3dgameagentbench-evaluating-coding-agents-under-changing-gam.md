---
title: "3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements"
authors:
  - "Yuanhang Xiao"
  - "Weijia Zhang"
  - "Qiyi Wang"
  - "Dongming Zhang"
  - "Zetao Lian"
  - "Ruiqi Chen"
  - "Yuhang Tian"
  - "Haozhe Wang"
  - "Haotian Ren"
  - "Honglin Lin"
  - "Huanxuan Liao"
  - "Zichen Xu"
  - "Xiatao Sun"
  - "Shuo Lu"
  - "Yunyi Yang"
  - "Juanxi Tian"
  - "Runkun Chen"
  - "Liyang Li"
  - "Jianyong Xia"
  - "Guangyue Peng"
  - "Cheng Yang"
  - "Fanjunduo Wei"
  - "Shijie Guo"
  - "Ellis Xu"
  - "Qiuhe Hong"
  - "Yanjie Liang"
  - "Chenxin Li"
  - "Ming Xu"
  - "Shubo Li"
  - "Zequn Xie"
  - "Haoyang Zhang"
  - "Guanyu Jiang"
  - "Qiliang Liang"
  - "Shuwen Xu"
  - "Haodong Li"
  - "Zhenheng Tang"
  - "Yanjun Zhao"
  - "Hao Wang"
  - "Xianpan Zhou"
  - "Dubing Chen"
  - "Zihan Wang"
  - "Weijie Wang"
  - "Pyuyi Chufeng Huang"
  - "Yifan Zhou"
  - "Hongbo Wang"
  - "Tianfu Wang"
  - "Hongshan Lin"
  - "Junwei He"
  - "Jianye Pang"
  - "Junyi Zhu"
  - "Yunhao Zhuang"
  - "Zenghao Guan"
  - "Wei Feng"
  - "Chunji Lv"
  - "Songhan Zuo"
  - "Xinyi Huang"
  - "Yuchen Li"
  - "Xiuyuan Zhu"
  - "Zihao Ji"
  - "Muzhen Cai"
  - "Siyuan Liang"
  - "Yuan Liu"
  - "Hao Wang"
  - "Haoning Xu"
  - "Xuanyi Liu"
  - "Junlong Li"
  - "Wenkui Yang"
  - "Yuzhe Zhang"
  - "Liyang Gao"
  - "Quan He"
  - "Siyuan Qiu"
  - "Juntao Li"
  - "Yupu Wang"
  - "Meng Liu"
  - "Ziyi Guo"
  - "Dehan Li"
  - "Jun Feng"
  - "Xiao Cui"
  - "Chenyue Wang"
  - "Junhao Shi"
  - "Bizhe Bai"
  - "Dongyang Chen"
  - "Jialin Zhang"
  - "Yuzheng Xu"
  - "Yifan Jiang"
  - "Jiehang Zhong"
  - "Diandian Zhang"
  - "Donghao Zhou"
  - "Yanzhe Liang"
  - "Chen Huang"
  - "Yucong Sun"
  - "Haojie Hu"
  - "Youxin Jiang"
year: 2026
venue: "arXiv preprint"
arxiv: "2612.41291"
doi: null
source: "https://arxiv.org/abs/2612.41291"
version_reviewed: "arXiv v1 HTML. Abstract, limitations"
topics:
  - "coding-agents"
  - "game-creation"
  - "agent-evaluation"
  - "regression-testing"
  - "procedural-content-codegen"
seed_rank: 2976
seed_batch: "frontier-2026-12-26"
reviewed: "2026-12-26"
pool: "game-ai"
relevance_score: 8
---

# 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements

## One-sentence takeaway

3DGameAgentBench evaluates coding agents that build browser-based 3D games over multi-turn dialogues by letting the request history decide, for each saved build, which behaviors to test and what each test should expect, which catches earlier features that later turns broke.

## Why it matters here

Game development with coding agents is iterative: requirements are added, revised and withdrawn. Checking only the latest request misses regressions, while replaying every earlier test penalizes changes the user asked for. A history-aware test oracle is directly useful for evaluating agents that build or modify games, including GRID COMMAND-style prototypes.

## Key ideas

- The benchmark follows 65 browser-based 3D games through 529 user requests.
- Agents are ranked on the delivered games, and selected tests are replayed across builds to find when failures first appear and whether requested changes persist.
- Among 25 agent configurations, the top two switched places when tests for earlier requirements still in force were added.
- Of 1,525 builds evaluated with both earlier and final-turn tests, 53 passed every final-turn test, and 25 of those failed at least one earlier test.
- In a separate study of 19 rule changes, 72 of 76 runs met the new rule when it took effect, and all 72 met it at every subsequent check through delivery.

## Caveats

- The retention study covers narrow cases; the authors say they are too narrow to estimate a benchmark-wide regression rate or rank agents by retention.
- Agents could consult earlier code and sometimes received reminders, so the role of conversation history alone is hard to isolate.
- Comparing builds needs a control that reaches the same situation in each build; the paper describes a spotlight test that sampled the wrong screen.

## Links

- Abstract: https://arxiv.org/abs/2612.41291
- HTML: https://arxiv.org/html/2612.41291
- PDF: https://arxiv.org/pdf/2612.41291
- Project page: https://3dgameagentbench.github.io/
