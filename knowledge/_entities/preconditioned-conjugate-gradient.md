---
title: "预条件共轭梯度（PCG）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "PCG"
  - "Preconditioned Conjugate Gradient"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 预条件共轭梯度（PCG）

## 术语解释

用预条件器改善系统性质，再通过共轭梯度迭代求解线性方程组，标准形式用于对称正定系统。

## 在文章中的用法

可用于隐式步骤中的某些线性子问题。速度取决于预条件质量和矩阵结构。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165 行

## 关联连接

- [[_entities/conditioning|条件数与病态问题]]
- [[_entities/physics-solver|物理求解器]]
- [[_entities/implicit-integration|隐式积分]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
