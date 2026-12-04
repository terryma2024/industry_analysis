---
title: "统一耦合求解"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Monolithic Coupling"
  - "Unified Solve"
  - "统一求解"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-816-bfemp-interpenetration-free-mpm-fem-coupling-with-barrier-contact.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 统一耦合求解

## 术语解释

把相互作用的物理系统写成同一个离散问题，联合求出多个子系统的状态和接触量。

## 在文章中的用法

刚体与软体可用统一求解处理强耦合。耦合问题规模和数值条件也会随之变化。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 147 行 · [SRC-robotics-816](../../raw/robotics-embodied-ai/documents/SRC-robotics-816-bfemp-interpenetration-free-mpm-fem-coupling-with-barrier-contact.md)

## 关联连接

- [[_entities/multiphysics-coupling|多物理耦合与耦合模块]]
- [[_entities/physics-solver|物理求解器]]
- [[_entities/bfemp|BFEMP｜基于屏障接触的 MPM–FEM 耦合]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
