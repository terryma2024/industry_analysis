---
title: "GPU 内核与算子"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "CUDA Kernel"
  - "GPU Kernel"
  - "GPU 算子"
  - "Kernel Optimization"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-834-nvidia-isaac-gym-gpu-physics-simulation-for-robot-learning.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# GPU 内核与算子

## 术语解释

在 GPU 上并行执行的计算函数。较大的算子可由一个或多个内核实现。

## 在文章中的用法

接触或矩阵运算可通过数据布局、并行结构和内存访问优化，收益需要用目标任务实测。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 95、105、159、305 行 · [SRC-robotics-834](../../raw/robotics-embodied-ai/documents/SRC-robotics-834-nvidia-isaac-gym-gpu-physics-simulation-for-robot-learning.md)

## 关联连接

- [[_entities/parallel-simulation|大规模并行仿真]]
- [[_entities/profiling|性能剖析（Profiling）]]
- [[_entities/device-transfer|设备间数据传输与访存]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
