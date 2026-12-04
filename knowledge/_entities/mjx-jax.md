---
title: "MJX-JAX｜MuJoCo 的 JAX 后端"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "MJX-JAX"
  - "MuJoCo XLA"
  - "JAX Backend"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md
tags: [entity/simulation-tool, simulation, industry/robotics-embodied-ai]
status: active
---

# MJX-JAX｜MuJoCo 的 JAX 后端

## 术语解释

将 MuJoCo 的一部分仿真计算提供为 JAX 运算，可按支持范围使用 JIT、批处理与自动微分。

## 在文章中的用法

文中用它说明可微仿真。一个项目是否能求导仍需检查具体模型、接触和求解器配置。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 283 行 · [SRC-robotics-620](../../raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md)

## 关联连接

- [[_entities/mujoco|MuJoCo｜机器人动力学引擎]]
- [[_entities/automatic-differentiation|自动微分]]
- [[_entities/differentiable-simulation|可微仿真]]
- [[_entities/mujoco-warp|MuJoCo Warp｜MuJoCo 的并行 GPU 后端]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
