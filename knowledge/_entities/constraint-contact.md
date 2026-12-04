---
title: "约束式接触"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Constraint Contact"
  - "Constraint-Based Contact"
  - "接触约束"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 约束式接触

## 术语解释

把接触条件写入约束问题，由求解器计算满足相应条件的约束力或冲量。

## 在文章中的用法

引擎可采用不同的软化和摩擦处理方式，判断效果应检查穿透、滑移和求解误差。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 151–157、165 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/penalty-contact|罚函数接触]]
- [[_entities/contact-dynamics|接触动力学]]
- [[_entities/projected-gauss-seidel|投影高斯–赛德尔（PGS）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
