---
title: 仿真可微分接口
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases: [Differentiable Interface, Differentiable Simulation Interface, 可微分接口]
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 仿真可微分接口

## 术语解释

允许调用方从仿真目标或状态求得相对于指定输入、控制动作或参数的导数的软件接口。

## 在文章中的用法

全链路图把可微分接口列为环境能力。用于优化控制或辨识参数前，需要确认支持求导的变量、模块和接触工况。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 59、275–283 行 · [SRC-robotics-620](../../raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md)

## 关联连接

- [[_entities/differentiable-simulation|可微仿真]]
- [[_entities/automatic-differentiation|自动微分]]
- [[_entities/mjx-jax|MJX-JAX]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
