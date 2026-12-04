---
title: "行为克隆（BC）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "BC"
  - "Behavior Cloning"
  - "Behaviour Cloning"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-814-the-end-of-robot-learning-and-the-last-research-agenda.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 行为克隆（BC）

## 术语解释

把专家示范中的观测和动作配对，用监督学习训练策略预测专家动作。

## 在文章中的用法

策略在运行中可能遇见训练数据未覆盖的状态，错误会沿轨迹累积。仿真交互可补试这些状态。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 346 行 · [SRC-robotics-814](../../raw/robotics-embodied-ai/documents/SRC-robotics-814-the-end-of-robot-learning-and-the-last-research-agenda.md)

## 关联连接

- [[_entities/ImitationLearning|Imitation Learning 模仿学习]]
- [[_entities/supervised-fine-tuning|监督微调（SFT）]]
- [[_entities/rl-post-training|仿真强化学习后训练]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
