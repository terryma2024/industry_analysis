---
title: "碰撞体"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Collider"
  - "Collision Geometry"
  - "碰撞几何"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 碰撞体

## 术语解释

物理引擎用来判断物体能否重叠、在哪里接触的几何代理。

## 在文章中的用法

视觉模型可用详细网格，碰撞体可用盒、球、凸分解或距离场。选型会改变机器人实际能触到的表面。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 67–81、103 行 · [SRC-robotics-815](../../raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md)

## 关联连接

- [[_entities/collision-detection|碰撞检测]]
- [[_entities/convex-hull|凸包]]
- [[_entities/signed-distance-field|有符号距离场（SDF）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
