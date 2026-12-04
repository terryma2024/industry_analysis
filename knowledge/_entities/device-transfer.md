---
title: "设备间数据传输与访存"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Device Transfer"
  - "Device Copy"
  - "设备间复制"
  - "GPU 访存"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 设备间数据传输与访存

## 术语解释

访存指读写内存，设备间传输指状态或图像在 CPU、GPU 或其他设备之间移动。二者都会占用带宽和等待时间。

## 在文章中的用法

减少重复复制或按需生成观测，可改善端到端吞吐。测试应包含同步和数据传输成本。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 159、305 行 · [SRC-robotics-828](../../raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md)

## 关联连接

- [[_entities/gpu-kernel|GPU 内核与算子]]
- [[_entities/parallel-simulation|大规模并行仿真]]
- [[_entities/profiling|性能剖析（Profiling）]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
