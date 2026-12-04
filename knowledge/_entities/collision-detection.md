---
title: "碰撞检测"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Collision Detection"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 碰撞检测

## 术语解释

根据碰撞几何确定物体是否重叠或即将接触，通常还计算接触位置、法向等信息。

## 在文章中的用法

仿真中需要先发现候选接触，再交给接触模型或求解器计算响应。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 81、131、165、234 行 · [SRC-robotics-815](../../raw/robotics-embodied-ai/documents/SRC-robotics-815-nvidia-physx-colliders-and-collision-setup.md)

## 关联连接

- [[_entities/collider|碰撞体]]
- [[_entities/continuous-collision-detection|连续碰撞检测（CCD）]]
- [[_entities/gjk|GJK｜凸形体相交与距离算法]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
