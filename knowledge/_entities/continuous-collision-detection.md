---
title: "连续碰撞检测（CCD）"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "CCD"
  - "Continuous Collision Detection"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 连续碰撞检测（CCD）

## 术语解释

检查整个时间步中的扫过路径，估计是否以及何时发生接触。

## 在文章中的用法

快速运动的夹爪可能在两次瞬时检测间跨过薄物体。CCD 用于降低这类穿越。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165 行 · [SRC-robotics-815](../../raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md)

## 关联连接

- [[_entities/collision-detection|碰撞检测]]
- [[_entities/time-stepping|时间积分与时间步]]
- [[_entities/incremental-potential-contact|增量势能接触（IPC）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
