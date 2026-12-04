---
title: "SuperMimic｜可微世界模型驱动的人形控制"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "SuperMimic"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md
tags: [entity/simulation-tool, simulation, industry/robotics-embodied-ai]
status: active
---

# SuperMimic｜可微世界模型驱动的人形控制

## 术语解释

先在仿真中收集人形状态转移，再拟合可微动力学模型，从模型内短程预测传播梯度以优化动作跟踪策略。

## 在文章中的用法

文章用它举例说明把快速物理仿真与可微代理分工，可分别检验仿真样本质量和代理预测误差。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 188、283 行 · [SRC-robotics-824](../../raw/robotics-embodied-ai/documents/SRC-robotics-824-supermimic-scaling-humanoid-whole-body-control-with-one-differentiable-world-mod.md)

## 关联连接

- [[_entities/mujoco-warp|MuJoCo Warp｜MuJoCo 的并行 GPU 后端]]
- [[_entities/learned-dynamics|学习式动力学]]
- [[_entities/differentiable-simulation|可微仿真]]
- [[_entities/motion-tracking|动作跟踪]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
