---
title: "MuJoCo Warp｜MuJoCo 的并行 GPU 后端"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "MuJoCo Warp"
  - "MJWarp"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-621-mujoco-warp-features-limitations-and-determinism.md
tags: [entity/simulation-tool, simulation, industry/robotics-embodied-ai]
status: active
---

# MuJoCo Warp｜MuJoCo 的并行 GPU 后端

## 术语解释

用 NVIDIA Warp 实现的 MuJoCo GPU 仿真后端，面向批量机器人动力学计算。

## 在文章中的用法

SuperMimic 从它采集状态转移样本，策略的梯度则来自另外训练的可微代理模型。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 188、283 行 · [SRC-robotics-621](../../raw/robotics-embodied-ai/documents/SRC-robotics-621-mujoco-warp-features-limitations-and-determinism.md)

## 关联连接

- [[_entities/mujoco|MuJoCo｜机器人动力学引擎]]
- [[_entities/parallel-simulation|大规模并行仿真]]
- [[_entities/supermimic|SuperMimic｜可微世界模型驱动的人形控制]]
- [[_entities/mjx-jax|MJX-JAX｜MuJoCo 的 JAX 后端]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
