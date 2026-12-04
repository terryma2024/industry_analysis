---
title: "时间积分与时间步"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Time Integration"
  - "Time Stepping"
  - "Time Step"
  - "仿真步长"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 时间积分与时间步

## 术语解释

用当前状态和一段时间内的动力学近似求出下一个离散时刻的状态。

## 在文章中的用法

仿真器可以连续推进多个物理步才生成一次图像，物理步长与策略推理周期各自配置。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165、293–295 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/explicit-integration|显式积分]]
- [[_entities/implicit-integration|隐式积分]]
- [[_entities/state-transition|状态转移]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
