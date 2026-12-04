---
title: "物理求解器"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Physics Solver"
  - "Solver"
  - "经典求解器"
  - "求解器"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 物理求解器

## 术语解释

在给定离散模型、输入与约束后，计算下一状态或所需接触力等未知量的数值算法或模块。

## 在文章中的用法

牛顿法、PGS 可以服务不同求解问题，同一引擎可包含多个专用求解器。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 57–59、95、105、127–165、305 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/physics-engine|物理引擎]]
- [[_entities/solver-convergence|求解器收敛]]
- [[_entities/contact-dynamics|接触动力学]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
