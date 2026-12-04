---
title: Calibration 标定
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - Calibration
  - 标定
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/process
  - industry/robotics-embodied-ai
  - umi
status: active
---

# Calibration 标定

## 初学者解释

标定是确定传感器参数和传感器之间几何关系的过程。

例子包括相机内参、鱼眼畸变、相机和 LiDAR 的外参、相机和夹爪 TCP 的关系。

容易误解：标定不是一次性小步骤。标定质量会直接影响轨迹、训练数据和最终机器人执行。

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

用独立测量对齐仿真与真机的几何、相机、传感器或动力学参数。标定材料和执行器时，可以改变施力条件后再验证响应。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 93、118–125、332 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/system-identification|系统辨识（System ID）]]
- [[_entities/physical-real-to-sim|Physical Real2Sim｜物理重建]]
- [[_entities/sensor-simulation|传感器仿真]]
- [[CoordinateFrame]]
- [[TimeSynchronization]]
- [[FisheyeCamera]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
