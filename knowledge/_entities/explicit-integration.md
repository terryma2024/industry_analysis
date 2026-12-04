---
title: "显式积分"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Explicit Integration"
  - "Explicit"
  - "显式"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 显式积分

## 术语解释

用已知的当前或中间状态直接计算下一步，通常无需跨整系统解下一时刻的隐式方程。

## 在文章中的用法

单步实现常较直接。面对刚性材料或紧耦合系统，为保持稳定可能需要较小步长。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165、283 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/time-stepping|时间积分与时间步]]
- [[_entities/implicit-integration|隐式积分]]
- [[_entities/numerical-stability|数值稳定性]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
