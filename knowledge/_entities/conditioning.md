---
title: "条件数与病态问题"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Condition Number"
  - "Conditioning"
  - "κ"
  - "病态"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 条件数与病态问题

## 术语解释

条件数衡量求解结果对输入误差的敏感程度，线性系统中常由矩阵范数及其逆的范数刻画。

## 在文章中的用法

文中用海森矩阵的条件数说明优化地形的各个方向可相差很大，预条件可改善迭代效率。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 153–157 行

## 关联连接

- [[_entities/hessian|海森矩阵（Hessian）]]
- [[_entities/solver-convergence|求解器收敛]]
- [[_entities/preconditioned-conjugate-gradient|预条件共轭梯度（PCG）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
