---
title: Action 动作
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - Action
  - 动作
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/model-field
  - industry/robotics-embodied-ai
  - umi
status: active
---

# Action 动作

## 初学者解释

Action 是模型输出给机器人执行的控制指令。

它可以是关节角、关节速度、末端位姿增量、夹爪开合宽度等。

UMI 关心 action 表示，是因为手持设备采到的人类动作必须变成机器人可执行的 action。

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

策略发出的控制输入，可为关节目标、力矩或末端位姿增量。仿真环境收到动作后推进物理，动作与底层命令之间可能还有控制器。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 293–295 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/state-transition|状态转移]]
- [[_entities/controller|控制器与底层运动控制]]
- [[_entities/action-chunk|动作块]]
- [[Observation]]
- [[PolicyModel]]
- [[GripperWidth]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
