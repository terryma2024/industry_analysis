---
title: "多物理耦合与耦合模块"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Multiphysics Coupling"
  - "Coupler"
  - "耦合模块"
  - "多物理场耦合"
  - "双向耦合"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf
  - raw/robotics-embodied-ai/documents/SRC-robotics-633-genesis-world-official-repository-and-license.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-676-genesis-latest-coupling-legacy-sap-and-ipc-models.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 多物理耦合与耦合模块

## 术语解释

让不同材料、物理模型或求解器交换力、速度和形变等量，从而共同决定下一状态。Coupler 负责这类交换。

## 在文章中的用法

机械夹爪挤压软物会改变接触点，软物的反作用力也会改变夹爪运动，需要考虑双向作用。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 59、105、131–147 行 · [SRC-robotics-819](../../raw/robotics-embodied-ai/documents/SRC-robotics-819-a-dynamic-duo-of-finite-elements-and-material-points.pdf) · [SRC-robotics-633](../../raw/robotics-embodied-ai/documents/SRC-robotics-633-genesis-world-official-repository-and-license.md) · [SRC-robotics-676](../../raw/robotics-embodied-ai/documents/SRC-robotics-676-genesis-latest-coupling-legacy-sap-and-ipc-models.md)

## 关联连接

- [[_entities/unified-solve|统一耦合求解]]
- [[_entities/contact-force|接触力]]
- [[_entities/bfemp|BFEMP｜基于屏障接触的 MPM–FEM 耦合]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
