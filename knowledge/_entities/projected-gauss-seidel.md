---
title: "投影高斯–赛德尔（PGS）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "PGS"
  - "Projected Gauss-Seidel"
  - "投影高斯赛德尔"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 投影高斯–赛德尔（PGS）

## 术语解释

依次更新变量并把每次结果投影回允许范围，后续更新使用本轮已经得到的新值。

## 在文章中的用法

接触法向力和摩擦等带约束的未知量可用此方法迭代。约束强耦合时可能需要更多轮。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 153–157、165 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/newton-method|牛顿法（Newton Solver）]]
- [[_entities/constraint-contact|约束式接触]]
- [[_entities/steel-solver|Steel｜Newton 的关节刚体求解器]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
