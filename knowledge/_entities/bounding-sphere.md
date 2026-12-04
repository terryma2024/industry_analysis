---
title: "包围球"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Bounding Sphere"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 包围球

## 术语解释

完整包住目标物体的球，可用中心和半径快速进行重叠筛选，也可用作粗略碰撞体。

## 在文章中的用法

不规则物品会留下较多空余空间，附近密集接触容易因近似而提前触发。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 73 行 · [SRC-robotics-815](../../raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md)

## 关联连接

- [[_entities/primitive-shape|基本几何体]]
- [[_entities/bounding-box|包围盒]]
- [[_entities/collider|碰撞体]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
