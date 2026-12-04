---
title: "MuJoCo｜机器人动力学引擎"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "MuJoCo"
  - "Multi-Joint Dynamics with Contact"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md
tags: [entity/simulation-tool, simulation, industry/robotics-embodied-ai]
status: active
---

# MuJoCo｜机器人动力学引擎

## 术语解释

面向多关节系统和接触仿真的物理引擎，常用于机器人控制、学习和实验。

## 在文章中的用法

文中以其凸接触求解建模说明数学表达如何影响数值成本。JAX 和 Warp 路径也分别出现在文中。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 40、151–157、188、283 行 · [SRC-robotics-619](../../raw/robotics-embodied-ai/documents/SRC-robotics-619-mujoco-computation-contact-models-and-solvers.md)

## 关联连接

- [[_entities/physics-engine|物理引擎]]
- [[_entities/convex-optimization|凸优化]]
- [[_entities/mjx-jax|MJX-JAX｜MuJoCo 的 JAX 后端]]
- [[_entities/mujoco-warp|MuJoCo Warp｜MuJoCo 的并行 GPU 后端]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
