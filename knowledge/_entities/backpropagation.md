---
title: "反向传播"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Backpropagation"
  - "反传梯度"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 反向传播

## 术语解释

沿计算图把后续目标对中间值的导数逐层传回初始参数或动作，计算优化所需梯度。

## 在文章中的用法

SuperMimic 让训练目标的梯度经过短程预测轨迹回到策略，物理状态仍按时间向前推进。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 283 行 · [SRC-robotics-824](../../raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md)

## 关联连接

- [[_entities/gradient|梯度]]
- [[_entities/automatic-differentiation|自动微分]]
- [[_entities/differentiable-simulation|可微仿真]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
