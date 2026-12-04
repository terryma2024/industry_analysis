---
title: Rollout 策略交互试跑
type: entity
date_created: 2026-06-02
last_updated: 2026-12-04
aliases:
  - Rollout
  - 真机执行评测
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/robotics-embodied-ai/08-umi-gripper-research-and-business-plan.md
tags:
  - entity/evaluation
  - industry/robotics-embodied-ai
  - umi
status: active
---

# Rollout 策略交互试跑

## 初学者解释

Rollout 指让一个策略在仿真或真实环境中执行一段任务，并记录交互结果。

在 UMI 项目里，通常用真机 rollout 检验训练后的策略能否完成任务。

容易误解：训练 loss 低不等于机器人成功率高，rollout 才是关键检验。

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

在仿真或真机中运行策略，从初始条件推进若干步并记录交互轨迹。它可以用于采集、评测和训练。原文的 rollout latency 指特定采集系统的平均单步耗时。 [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 206、293–299 行。

## 关联连接

- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
- [[_entities/Trajectory|Trajectory 轨迹]]
- [[_entities/rollout-collector|Rollout Collector｜交互经验采集器]]
- [[_entities/simulation-evaluation|仿真评估]]
- [[_entities/Latency|Latency 延迟]]
- [[Baseline]]
- [[PolicyModel]]
- [[QualityControl]]
- [[robotics-embodied-ai/08-umi-gripper-research-and-business-plan|UMI Gripper 研究与业务计划]]
- [[_entities/README|UMI 技术术语实体索引]]
