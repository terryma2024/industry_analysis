---
title: "混合流水线与计算交叠"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Hybrid Pipeline"
  - "计算交叠"
  - "推理与仿真流水线"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 混合流水线与计算交叠

## 术语解释

把不同计算阶段分配给可并发的资源或环境批次，在一批等待推理时推进其他独立的计算。

## 在文章中的用法

RLinf 用它提高环境与模型利用率。需要核对依赖、同步策略和显存占用。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 295、299、305 行 · [SRC-robotics-828](../../raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md)

## 关联连接

- [[_entities/device-transfer|设备间数据传输与访存]]
- [[_entities/policy-inference|策略推理]]
- [[_entities/rollout-collector|Rollout Collector｜交互经验采集器]]
- [[_entities/rlinf|RLinf｜大规模强化学习基础设施]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
