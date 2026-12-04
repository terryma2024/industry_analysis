---
title: Gripper 夹爪
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - Gripper
  - 夹爪
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/hardware
  - industry/robotics-embodied-ai
  - umi
status: active
---

# Gripper 夹爪

## 初学者解释

Gripper 是机器人末端用来抓取、夹持、推动或接触物体的工具，中文常叫夹爪。

UMI 用手持夹爪，是为了让人类示教时的动作空间更像机器人，而不是用完整的人手动作。这样数据更容易迁移到机器人。

容易误解：夹爪不是越像人手越好。UMI 选择平行夹爪，是因为它简单、可控、和很多工业/协作机器人兼容。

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

仿真中需要描述指面碰撞形状、开合关节和驱动特性。夹持稳定性还受到法向力、摩擦及被抓物形变影响。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 65–81、147、190 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/collider|碰撞体]]
- [[_entities/contact-force|接触力]]
- [[_entities/friction|摩擦]]
- [[_entities/joint-constraints|关节与约束]]
- [[ParallelGripper]]
- [[SoftFinger]]
- [[GripperWidth]]
- [[EndEffector]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
