---
title: Imitation Learning 模仿学习
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - Imitation Learning
  - 模仿学习
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/method
  - industry/robotics-embodied-ai
  - umi
status: active
---

# Imitation Learning 模仿学习

## 初学者解释

模仿学习是让模型从示教数据中学习行为。

UMI 采集的数据主要用于模仿学习：人做任务，模型学人如何操作。

容易误解：模仿学习不是复制视频画面，而是学习“在这种观察下应该输出什么动作”。

## 补充说明

补充：在 UMI-like 数据采集业务中，这个术语既要按技术定义理解，也要按“是否影响可训练数据交付、质检和客户复现”来理解。初学者应优先掌握它和 observation、action、episode、schema、quality control 之间的关系。

## 在 UMI 数据闭环中的位置

- **采集侧：** 判断它是否影响传感器选择、操作者 SOP、标定、时间同步或原始数据质量。
- **处理侧：** 判断它是否影响轨迹恢复、字段设计、数据格式、episode 切分和质量等级。
- **训练/部署侧：** 判断它是否影响 policy 输入输出、机器人可执行性、rollout 成功率和跨本体迁移。

## 易错边界

- 不要只按字面翻译理解；在机器人数据里，它通常和坐标系、时间轴、动作表示、数据 schema 共同起作用。
- 不要把“能记录”误认为“可训练”；只有经过标定、同步、质检并能被训练代码读取的数据，才有稳定商业价值。
- 如果用于 ToB 交付，应明确记录字段定义、单位、采样率、质量等级和失败口径。

## 在机器人仿真中的用法

可以从真实遥操作、程序或仿真专家示范学习。原文讨论用大规模模仿学习初始化策略，再用仿真交互进行 RL 后训练。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 44、322、346 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/robot-demonstration|机器人示范]]
- [[_entities/behavior-cloning|行为克隆（BC）]]
- [[_entities/rl-post-training|仿真强化学习后训练]]
- [[PolicyModel]]
- [[DiffusionPolicy]]
- [[ActionChunkingTransformer]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
