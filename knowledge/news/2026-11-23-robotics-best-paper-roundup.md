---
title: 2026 机器人顶会论文盘点｜五条技术路径
type: news-summary
date_created: 2026-12-01
last_updated: 2026-12-01
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-803-2026-best-paper.md
tags: [industry/robotics-embodied-ai, robot-learning, conference-awards]
status: active
---

# 2026 机器人顶会论文盘点｜五条技术路径

> [!summary]
> Yuting 从四个机器人会议选了 12 项工作，按训练与推理、动作数据、物理交互、长程任务和现场执行归类。文章最值得保留的提问是：机器人做完整项任务需要多长时间，失败后能否恢复，又需要人工接管几次？

## 来源与入库状态

- 平台与署名：微信公众号「Lumina具身智能」，作者 Yuting。[微信原文](https://mp.weixin.qq.com/s/tUaMXFoKzvQ8HSbGcijKxA)
- 原文发布于 2026-11-23 18:20（北京时间），以微信原页时间字段核对。2026-12-01 入库。Defuddle 提取正文并保留图片链接，配图未单独归档或 OCR。[原文存档](../../raw/robotics-embodied-ai/documents/SRC-robotics-803-2026-best-paper.md) · [时间元数据](../../raw/robotics-embodied-ai/documents/SRC-robotics-803-defuddle-metadata.json)
- 文章按 C 级技术综述记录。奖项、项目和实验的核查范围见 [[_sources/wechat-2026-robotics-best-paper-roundup|文章来源卡]]。

## 文章梳理的五条路径

| 方向 | 文章所列工作 | 解决的具体问题 |
| --- | --- | --- |
| 训练与推理效率 | FlashSAC、SuperMimic、Muninn | 分别改善离策略训练吞吐、用共享动力学模型训练全身动作、复用扩散去噪计算 |
| 动作数据 | OmniRetarget | 将人体示范迁移到机器人身体，同时保留人体、物体与地形间的接触关系 |
| 物理交互 | NeuralActuator、SteadyTray、Do You Know Where Your Camera Is? | 分别从执行器遥测估计外力、补偿行走对托盘的扰动、显式输入相机几何以适应视角变化 |
| 长程任务 | SymSkill、LT-Mem、RoboTTT | 分别组合可调用的操作技能、维护物体变化历史、在策略内部保留更长的执行上下文 |
| 完整任务执行 | Picking Bins Empty、VL-Nav | 通过抓取回退清空料箱，或在未知环境中把自然语言指令转成导航目标 |

## 已核查的例子

- IEEE 的 2026 年最佳会议论文名单同时列出 OmniRetarget 和 SymSkill；IEEE 对 OmniRetarget 的报道还确认其获操作与运动类别奖。RSS 官方名单确认 FlashSAC、Muninn 和 NeuralActuator 分属三个奖项类别。[IEEE RAS](https://www.ieee-ras.org/awards-recognition/conference-awards/ieee-icra-best-conference-paper-award/) · [OmniRetarget 双奖](https://www.ieee-ras.org/lujie-yang-on-teaching-humanoid-robots-by-preserving-interactions/) · [RSS 2026](https://roboticsconference.org/2026/program/awards/)
- SuperMimic 作者报告，单张 H100 训练 3 小时后超过 SONIC 已发布模型在该基准上的归一化回报。129,514 段动作属于训练集，衡量的是训练动作覆盖。同一项目另有宇树 G1 真机演示。[SuperMimic 项目页](https://supermimic.github.io/)
- RoboTTT 论文报告了 8,000 时间步上下文，以及五分钟、十阶段装配任务。其 87% 增益是相对单步上下文基线的总体表现提升，依赖论文所用任务和基线。[RoboTTT 论文](https://arxiv.org/abs/2607.15275)

## 判断与跟踪问题

文章对 2027 年的判断是，竞争会向训练、感知、控制、记忆和恢复的协同移动。这个假设可以用具体工位验证。对拣选任务，应同时记录整箱完成率、节拍、重试次数与人工接管。对相机换位，应固定任务，在独立机位与背景上比较标定耗时及成功率。

1. 动作重定向和训练提速能省去多少重采集、训练与真机调试工时？需要在同一机器人和任务上核算。
2. 执行器遥测力估计在不同负载、温度和舵机批次下漂移多大？需要外力基准和留出测试。
3. 长程任务遇到物体移位、抓取失败或人工接管后，多久能恢复，是否会重复已完成步骤？需要记录失败至恢复的完整过程。

## 关联连接

- [[_sources/wechat-2026-robotics-best-paper-roundup|12 项工作与一级资料核查]]
- [[robotics-embodied-ai/00-index|机器人（具身智能）研究入口]]
- [[robotics-embodied-ai/07-training-data|机器人训练数据]]
- [[_syntheses/bilibili-robottt-long-context-robot-policy-deep-dive-2026-07-18|RoboTTT 既有深研]]
