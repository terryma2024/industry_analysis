---
title: "物质点法（MPM）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "MPM"
  - "Material Point Method"
  - "物质点法"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 物质点法（MPM）

## 术语解释

用随物质运动的粒子保存质量、速度和材料状态，并在背景网格上计算更新，再把结果传回粒子。

## 在文章中的用法

文中用它说明大形变及雪、砂等材料的模拟方法。网格分辨率、粒子传输和材料模型都会影响结果。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 131–137、165、283 行 · [SRC-robotics-819](../../raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf)

## 关联连接

- [[_entities/discretization|离散化]]
- [[_entities/finite-element-method|有限元法（FEM）]]
- [[_entities/gigascale-mpm|Gigascale MPM｜稀疏分布式物质点仿真]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
