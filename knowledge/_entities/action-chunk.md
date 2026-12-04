---
title: "动作块"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Action Chunk"
  - "Action Chunking"
  - "一组动作"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 动作块

## 术语解释

策略一次预测连续多个控制步的动作，让环境在下一次调用模型前执行其中一段。

## 在文章中的用法

物理仍按步推进，相机画面可在需要新观测时再生成。动作块太长可能延迟反馈纠偏。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 295 行 · [SRC-robotics-828](../../raw/robotics-embodied-ai/documents/SRC-robotics-828-rlinf-behavior-rollout-system-optimization.md)

## 关联连接

- [[_entities/Action|Action 动作]]
- [[_entities/vision-language-action-model|视觉语言动作模型（VLA）]]
- [[_entities/on-demand-observation|按需观测]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
