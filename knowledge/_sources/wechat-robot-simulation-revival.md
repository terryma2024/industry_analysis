---
title: 机器人仿真为何再次受到关注｜微信文章来源卡
type: source
date_created: 2026-12-04
last_updated: 2026-12-04
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-812-cl-o-from-robot-use-to-robot-dev-agents.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-813-real2worlds2real-scaling-self-improving-agentic-real2sim2real-for-robot-manipula.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-814-the-end-of-robot-learning-and-the-last-research-agenda.md
tags: [industry/robotics-embodied-ai, simulation, sim2real, robot-learning]
status: active
---

# 机器人仿真为何再次受到关注｜微信文章来源卡

具身纪元的 Sue&Marilyn 采访了 NVIDIA、Genesis AI、光轮等团队，讨论大模型如何改变仿真环境搭建、策略开发和评测工作。微信原页时间字段指向北京时间 2026-12-03 19:56。正文由 Defuddle 提取，配图保留外链，文末含少量微信界面文字。 [微信原文](https://mp.weixin.qq.com/s/pgPyuAB3yaYDZCWeP8pCLQ) · [日期元数据](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-publication-metadata.json)

## 证据与核查范围

| 来源 | 核查结果 |
| --- | --- |
| [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) · 具身纪元文章 | B 级访谈与行业解读，覆盖正文五节。行业分工、环境采购及平台竞争为作者判断。 |
| [SRC-robotics-812](../../raw/robotics-embodied-ai/documents/SRC-robotics-812-cl-o-from-robot-use-to-robot-dev-agents.md) · Cléo | 作者项目页描述开发智能体生成仿真示范，由训练后的策略实时驱动真机。团队展示空气曲棍球、颠球、插销和六臂叠杯，也报告绳子、纸张形变会妨碍迁移，系鞋带和折盒在仿真中仍需示例或指导。 [项目页](https://cleo.blog/) |
| [SRC-robotics-813](../../raw/robotics-embodied-ai/documents/SRC-robotics-813-real2worlds2real-scaling-self-improving-agentic-real2sim2real-for-robot-manipula.md) · Real2Worlds2Real | 预印本 v1 §3.2–3.3 支持数字孪生、场景变体与仿真策略迭代的流程。有真机交互记录时，团队用轨迹差校准物性。§4.1 的场景构建对照以每项任务 60 条真机示范训练 ACT 作为共同起点，真机按每项任务、每种方法各测 30 次。 [论文 v1](https://arxiv.org/html/2611.31098v1) |
| [SRC-robotics-814](../../raw/robotics-embodied-ai/documents/SRC-robotics-814-the-end-of-robot-learning-and-the-last-research-agenda.md) · Kyle Vedder | 作者提出大规模模仿学习预训练、传统物理仿真 RL 后训练与真机验证的路线，论证属于研究主张。正文归档时移除了导致 Defuddle 误选正文的嵌入推文。 [作者原文](https://vedder.io/misc/end_of_robot_learning.html) |

文章引用的其他团队性能数字保留在微信提取稿，尚未逐项核查。公开实验和演示由各研究团队报告，独立复现、训练成本和生产现场表现待验证。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]，可从术语页查看原文行号和补充的论文或官方文档。
- [[news/2026-12-03-robot-simulation-revival|机器人仿真新闻速记]]
- [[robotics-embodied-ai/00-source-capture-index|具身智能来源抽取索引]]
- [[_concepts/robot-contact-model-solver-and-sim2real-gap|接触模型、求解器与 Sim2Real 差距]]
