---
title: "GJK｜凸形体相交与距离算法"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "GJK"
  - "Gilbert-Johnson-Keerthi Algorithm"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# GJK｜凸形体相交与距离算法

## 术语解释

利用凸形体的支撑映射，在其闵可夫斯基差中逐步构造单纯形，判断相交或求分离距离。

## 在文章中的用法

常用于凸碰撞体间的窄相检测。发生重叠时可接 EPA 估计穿透深度。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 165 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/epa|EPA｜扩展多面体算法]]
- [[_entities/convex-hull|凸包]]
- [[_entities/collision-detection|碰撞检测]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
