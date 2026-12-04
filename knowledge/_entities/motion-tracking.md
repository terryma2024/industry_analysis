---
title: "动作跟踪"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Motion Tracking"
  - "Motion Imitation"
  - "全身动作跟踪"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 动作跟踪

## 术语解释

给定随时间变化的参考轨迹，控制机器人姿势和速度尽量跟随它。

## 在文章中的用法

SuperMimic 训练人形全身策略，跟踪误差可作为学习信号。可行性同时受接触、执行器和机器人形态约束。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 283 行 · [SRC-robotics-824](../../raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md)

## 关联连接

- [[_entities/controller|控制器与底层运动控制]]
- [[_entities/learned-dynamics|学习式动力学]]
- [[_entities/supermimic|SuperMimic｜可微世界模型驱动的人形控制]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
