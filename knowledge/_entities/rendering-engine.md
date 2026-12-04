---
title: "渲染与渲染引擎"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Rendering"
  - "Rendering Engine"
  - "仿真渲染"
  - "渲染器"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-827-gs-playground-high-throughput-photorealistic-simulator.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 渲染与渲染引擎

## 术语解释

把场景状态和相机模型转成图像、深度或分割图等观测的计算模块。

## 在文章中的用法

机器人视角图像需要同步当前物体位姿和相机。渲染消耗应纳入训练端到端计时。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 77、287–291、293、303、332 行 · [SRC-robotics-827](../../raw/robotics-embodied-ai/documents/SRC-robotics-827-gs-playground-high-throughput-photorealistic-simulator.md)

## 关联连接

- [[_entities/sensor-simulation|传感器仿真]]
- [[_entities/three-dimensional-gaussian-splatting|三维高斯泼溅（3DGS）]]
- [[_entities/batch-rendering|批量渲染]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
