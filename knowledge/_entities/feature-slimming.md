---
title: "仿真功能精简"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Feature Slimming"
  - "轻量化观测"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 仿真功能精简

## 术语解释

移除训练流程用不到的视窗、观测或附加计算，保留策略和评测实际依赖的功能。

## 在文章中的用法

RLinf 把它与按需观测、流水线配合使用。精简前后需核对任务状态和评测口径。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 295、299 行 · [SRC-robotics-828](../../raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md)

## 关联连接

- [[_entities/on-demand-observation|按需观测]]
- [[_entities/profiling|性能剖析（Profiling）]]
- [[_entities/rendering-engine|渲染与渲染引擎]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
