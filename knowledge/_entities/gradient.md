---
title: "梯度"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Gradient"
  - "梯度信息"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-658-differentiable-physics-simulations-with-contacts-do-they-have-correct-gradients.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-659-differentiable-simulation-of-hard-contacts-with-soft-gradients-for-learning-and.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 梯度

## 术语解释

标量目标对各输入变量的一阶偏导组成的向量。反向传播用链式法则逐步计算这些敏感度。

## 在文章中的用法

在推动任务中可考察施力微调怎样影响终点或目标值。接触变化附近可能只有局部可用的梯度。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 275–283 行 · [SRC-robotics-658](../../raw/robotics-embodied-ai/documents/SRC-robotics-658-differentiable-physics-simulations-with-contacts-do-they-have-correct-gradients.md) · [SRC-robotics-659](../../raw/robotics-embodied-ai/documents/SRC-robotics-659-differentiable-simulation-of-hard-contacts-with-soft-gradients-for-learning-and.md)

## 关联连接

- [[_entities/differentiable-simulation|可微仿真]]
- [[_entities/automatic-differentiation|自动微分]]
- [[_entities/hessian|海森矩阵（Hessian）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
