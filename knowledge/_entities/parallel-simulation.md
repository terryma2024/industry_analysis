---
title: "大规模并行仿真"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Parallel Simulation"
  - "Massively Parallel Environments"
  - "GPU 并行计算"
  - "并行环境"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-818-a-sparse-distributed-gigascale-resolution-material-point-method.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-831-unilab-a-heterogeneous-architecture-for-robot-rl.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-834-nvidia-isaac-gym-gpu-physics-simulation-for-robot-learning.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 大规模并行仿真

## 术语解释

同时推进多个可以独立更新的环境，利用 CPU 核、GPU 或多设备批量生成交互数据。

## 在文章中的用法

相似场景便于统一处理。场景规模差别大时要关注负载、显存和调度。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 59、133、159、258–269、289 行 · [SRC-robotics-818](../../raw/robotics-embodied-ai/documents/SRC-robotics-818-a-sparse-distributed-gigascale-resolution-material-point-method.md) · [SRC-robotics-831](../../raw/robotics-embodied-ai/documents/SRC-robotics-831-unilab-a-heterogeneous-architecture-for-robot-rl.md) · [SRC-robotics-834](../../raw/robotics-embodied-ai/documents/SRC-robotics-834-nvidia-isaac-gym-gpu-physics-simulation-for-robot-learning.md)

## 关联连接

- [[_entities/gpu-kernel|GPU 内核与算子]]
- [[_entities/heterogeneous-simulation-batch|异构仿真批次与填充]]
- [[_entities/simulation-throughput|仿真吞吐量与帧率]]
- [[_entities/isaac-gym|Isaac Gym｜GPU 并行仿真训练工具]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
