---
title: "控制器与底层运动控制"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Controller"
  - "Motion Control"
  - "控制器"
  - "System 0"
  - "低层动作控制"
  - "底层控制"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-812-cl-o-from-robot-use-to-robot-dev-agents.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 控制器与底层运动控制

## 术语解释

根据目标和系统观测输出驱动命令，以控制姿态、速度、力或轨迹。文章用 System 0 指较底层的动作控制层。

## 在文章中的用法

真机有控制周期和时延约束。高层给出“插进去”的目标后，底层仍要持续对齐并处理接触。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 206、222、230、244 行 · [SRC-robotics-812](../../raw/robotics-embodied-ai/documents/SRC-robotics-812-cl-o-from-robot-use-to-robot-dev-agents.md)

## 关联连接

- [[_entities/PolicyModel|Policy 策略模型]]
- [[_entities/classical-control|经典控制]]
- [[_entities/Latency|Latency 延迟]]
- [[_entities/motion-planning|任务规划与运动规划]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
