---
title: "数值稳定性"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Numerical Stability"
  - "仿真稳定性"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 数值稳定性

## 术语解释

计算过程对离散误差和扰动的放大能否受到控制，通常还与时间步、参数和求解算法有关。

## 在文章中的用法

物体抖动、能量异常增长或模拟发散是排查信号。精度需用额外实验评估。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 141、256 行 · [SRC-robotics-819](../../raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf)

## 关联连接

- [[_entities/solver-convergence|求解器收敛]]
- [[_entities/time-stepping|时间积分与时间步]]
- [[_entities/conditioning|条件数与病态问题]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
