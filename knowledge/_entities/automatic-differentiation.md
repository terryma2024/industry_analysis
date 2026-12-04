---
title: "自动微分"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Automatic Differentiation"
  - "AD"
  - "AutoDiff"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 自动微分

## 术语解释

按程序的基本运算应用链式法则，自动构建导数计算。

## 在文章中的用法

MJX-JAX 可通过 JAX 组合变换求导。高质量梯度仍要求数值实现和接触模型适合所用优化目标。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 283 行 · [SRC-robotics-620](../../raw/robotics-embodied-ai/documents/SRC-robotics-620-mujoco-xla-backend-comparison-and-differentiability.md)

## 关联连接

- [[_entities/gradient|梯度]]
- [[_entities/differentiable-simulation|可微仿真]]
- [[_entities/mjx-jax|MJX-JAX｜MuJoCo 的 JAX 后端]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
