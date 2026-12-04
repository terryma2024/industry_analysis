---
title: "仿真吞吐量与帧率"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Simulation Throughput"
  - "Rendering Throughput"
  - "图像总渲染吞吐量"
  - "交互吞吐量"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-827-gs-playground-high-throughput-photorealistic-simulator.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 仿真吞吐量与帧率

## 术语解释

度量单位时间完成的仿真步、交互样本或图像数量。帧率需要说明是单相机还是全部并行环境合计。

## 在文章中的用法

一个系统可高吞吐但单环境延迟仍较大。训练时还要算策略推理、传输和学习时间。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 141、159、287–305 行 · [SRC-robotics-827](../../raw/robotics-embodied-ai/documents/SRC-robotics-827-gs-playground-high-throughput-photorealistic-simulator.md)

## 关联连接

- [[_entities/batch-rendering|批量渲染]]
- [[_entities/parallel-simulation|大规模并行仿真]]
- [[_entities/profiling|性能剖析（Profiling）]]
- [[_entities/Latency|Latency 延迟]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
