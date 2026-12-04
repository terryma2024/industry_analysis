---
title: "牛顿法（Newton Solver）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Newton Solver"
  - "Newton Method"
  - "牛顿求解器"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 牛顿法（Newton Solver）

## 术语解释

利用局部导数信息迭代求根或做优化。优化中常通过海森矩阵和梯度计算更新方向。

## 在文章中的用法

文章比较它和 PGS 的每轮成本及收敛表现。后文的 Newton Physics 是一个软件项目名称。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 153–157、165 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/hessian|海森矩阵（Hessian）]]
- [[_entities/convex-optimization|凸优化]]
- [[_entities/projected-gauss-seidel|投影高斯–赛德尔（PGS）]]
- [[_entities/newton-physics|Newton Physics｜机器人仿真引擎]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
