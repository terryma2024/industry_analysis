---
title: 质量与惯量
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases: [Mass, Inertia, Moment of Inertia, 质量, 惯量, 转动惯量]
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 质量与惯量

## 术语解释

质量决定刚体在给定合力下的平动加速度。转动惯量还取决于质量相对旋转轴的分布，影响给定力矩下的转动响应。

## 在文章中的用法

全链路图把质量列为物理参数。外形相同的两个物体可以有不同的质量或重心，抓取、抛接和碰撞时的响应也会不同。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 59 行配图 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/physical-parameters|物理参数]]
- [[_entities/rigid-body-dynamics|刚体动力学]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
