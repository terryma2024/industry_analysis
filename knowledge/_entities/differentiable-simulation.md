---
title: "可微仿真"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Differentiable Simulation"
  - "Differentiable Physics"
  - "可微仿真器"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-658-differentiable-physics-simulations-with-contacts-do-they-have-correct-gradients.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-659-differentiable-simulation-of-hard-contacts-with-soft-gradients-for-learning-and.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 可微仿真

## 术语解释

能计算或近似计算仿真输出或目标对输入、参数和控制动作的导数，从而支持梯度优化。

## 在文章中的用法

这可以用来拟合参数或优化控制。碰撞切换使梯度质量尤其值得单独验证。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 271–283、313 行 · [SRC-robotics-658](../../raw/robotics-embodied-ai/documents/SRC-robotics-658-differentiable-physics-simulations-with-contacts-do-they-have-correct-gradients.md) · [SRC-robotics-659](../../raw/robotics-embodied-ai/documents/SRC-robotics-659-differentiable-simulation-of-hard-contacts-with-soft-gradients-for-learning-and.md)

## 关联连接

- [[_entities/gradient|梯度]]
- [[_entities/automatic-differentiation|自动微分]]
- [[_entities/learned-dynamics|学习式动力学]]
- [[_entities/mjx-jax|MJX-JAX｜MuJoCo 的 JAX 后端]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
