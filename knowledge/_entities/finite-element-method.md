---
title: "有限元法（FEM）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "FEM"
  - "Finite Element Method"
  - "显式 FEM"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 有限元法（FEM）

## 术语解释

把物体划分为有限单元，用局部基函数近似位移等连续场，再组装出全局方程。

## 在文章中的用法

适合求取柔体变形和应力。遇到极大形变时需考虑网格畸变和材料模型。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 131–137、165、283 行 · [SRC-robotics-819](../../raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf)

## 关联连接

- [[_entities/discretization|离散化]]
- [[_entities/material-model|材料模型与本构关系]]
- [[_entities/material-point-method|物质点法（MPM）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
