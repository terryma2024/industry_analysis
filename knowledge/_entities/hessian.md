---
title: "海森矩阵（Hessian）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Hessian"
  - "Hessian Matrix"
  - "海森矩阵"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 海森矩阵（Hessian）

## 术语解释

由目标函数的二阶偏导组成的矩阵，描述局部曲率及不同变量方向间的关系。

## 在文章中的用法

牛顿法借助曲率构造局部更新方向。矩阵大小、稀疏性及条件数会影响成本。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 153–157 行

## 关联连接

- [[_entities/newton-method|牛顿法（Newton Solver）]]
- [[_entities/conditioning|条件数与病态问题]]
- [[_entities/gradient|梯度]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
