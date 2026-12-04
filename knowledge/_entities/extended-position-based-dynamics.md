---
title: "扩展基于位置的动力学（XPBD）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "XPBD"
  - "Extended Position Based Dynamics"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-833-xpbd-position-based-simulation-of-compliant-constrained-dynamics.pdf
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 扩展基于位置的动力学（XPBD）

## 术语解释

在基于位置的约束迭代中引入柔度和累积乘子，使约束刚度的表达更易跨时间步与迭代设置对齐。

## 在文章中的用法

常用于柔性或约束丰富的场景。仍应核对迭代误差、碰撞处理和任务相关受力。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165 行 · [SRC-robotics-833](../../raw/robotics-embodied-ai/documents/SRC-robotics-833-xpbd-position-based-simulation-of-compliant-constrained-dynamics.pdf)

## 关联连接

- [[_entities/constraint-contact|约束式接触]]
- [[_entities/physics-solver|物理求解器]]
- [[_entities/time-stepping|时间积分与时间步]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
