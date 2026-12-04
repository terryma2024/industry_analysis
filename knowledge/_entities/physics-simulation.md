---
title: "物理仿真"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Physics Simulation"
  - "Physics-based Simulation"
  - "物理模拟"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 物理仿真

## 术语解释

用力学模型和数值算法，依据当前状态、动作及约束计算系统随时间的变化。

## 在文章中的用法

训练采集链路中的物理步骤更新关节、物体及接触状态，更新后的状态可交给渲染器生成相机画面。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 57、165、293 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/robot-simulation|机器人仿真]]
- [[_entities/state-transition|状态转移]]
- [[_entities/time-stepping|时间积分与时间步]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
