---
title: End-Effector 末端执行器
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - End-Effector
  - EE
  - 末端执行器
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/hardware
  - industry/robotics-embodied-ai
  - umi
status: active
---

# End-Effector 末端执行器

## 初学者解释

End-effector 是机器人手臂末端真正和环境交互的部分，比如夹爪、吸盘、焊枪、工具。

报告里 EE 是 end-effector 的缩写，EE pose 就是末端执行器的位姿。

容易误解：机器人手臂的“末端”不一定是最后一个关节，而是实际执行任务的工具坐标。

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

仿真机器人末端常配夹爪等工具。文中的交互模型可接收末端轨迹及夹爪开合来预测场景变化。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 190、230 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/Gripper|Gripper 夹爪]]
- [[_entities/Action|Action 动作]]
- [[_entities/Trajectory|Trajectory 轨迹]]
- [[_entities/learned-dynamics|学习式动力学]]
- [[Gripper]]
- [[ToolCenterPoint]]
- [[Action]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
