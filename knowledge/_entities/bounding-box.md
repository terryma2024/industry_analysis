---
title: "包围盒"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Bounding Box"
  - "几何包围盒"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 包围盒

## 术语解释

完整包住目标物体的盒。按世界坐标轴对齐时称 AABB，允许旋转对齐目标时可用 OBB。

## 在文章中的用法

适合先筛掉相距远的物体。把包围盒直接用于精密抓取会改变可用空间。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 73 行 · [SRC-robotics-815](../../raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md)

## 关联连接

- [[_entities/primitive-shape|基本几何体]]
- [[_entities/bounding-sphere|包围球]]
- [[_entities/collider|碰撞体]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
