---
title: "按需观测"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "On-demand Observation"
  - "按需渲染"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 按需观测

## 术语解释

在策略确实需要新观测时才计算相机图像等传感器输出，其他步骤可只更新物理。

## 在文章中的用法

RLinf 的 BEHAVIOR 优化借助动作块减少图像生成，同时仍要符合模型预期的观测时序。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 295、299 行 · [SRC-robotics-828](../../raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md)

## 关联连接

- [[_entities/action-chunk|动作块]]
- [[_entities/sensor-simulation|传感器仿真]]
- [[_entities/rollout-collector|Rollout Collector｜交互经验采集器]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
