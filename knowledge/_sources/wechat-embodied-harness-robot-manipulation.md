---
title: Embodied-Harness｜微信文章来源卡
type: source
date_created: 2026-12-01
last_updated: 2026-12-01
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-807-rsi-embodied-harness-59-2-82-4.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-808-embodied-harness-towards-recursive-self-improvement-for-robotic-manipulation.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-809-embodied-harness-official-project-page.md
tags: [industry/robotics-embodied-ai, robot-learning, harness-engineering, rsi]
status: active
---

# Embodied-Harness｜微信文章来源卡

「青稞Robotics」介绍了浙江大学与华中科技大学提出的 Embodied-Harness。文章的主要论点是，机器人操作的改进可以来自对既有轨迹的诊断和对执行指南的修订。文章提要及验证问题见 [[news/2026-11-25-embodied-harness-robot-manipulation|新闻速记]]。

## 归档记录

| 来源 | 证据范围 |
| --- | --- |
| [SRC-robotics-807](../../raw/robotics-embodied-ai/documents/SRC-robotics-807-rsi-embodied-harness-59-2-82-4.md) | C 级研究解读。Defuddle 提取微信正文，保留配图链接与少量界面文字。原页时间字段指向北京时间 2026-11-25 10:05，未提取到独立的文章署名字段值。[微信原文](https://mp.weixin.qq.com/s/B7Vnk7Kt8OArNwY0gHzwwQ) · [发布日期元数据](../../raw/robotics-embodied-ai/documents/SRC-robotics-807-publication-metadata.json) |
| [SRC-robotics-808](../../raw/robotics-embodied-ai/documents/SRC-robotics-808-embodied-harness-towards-recursive-self-improvement-for-robotic-manipulation.md) | S 级预印本，作者原始实验结果。arXiv 首版为 2026-11-20，核对固定于 2026-11-23 的 v2。[版本记录](https://arxiv.org/abs/2611.27689v2) · [论文全文](https://arxiv.org/html/2611.27689v2) |
| [SRC-robotics-809](../../raw/robotics-embodied-ai/documents/SRC-robotics-809-embodied-harness-official-project-page.md) | S 级作者项目页，确认两个研究机构、Actor／Reflector 工作流和 Piper 共成功 29 次／30 次。页面与论文同属研究团队。[作者项目页](https://embodied-harness.github.io/) |

## 关键说法核查

| 文章说法 | 核查结果 |
| --- | --- |
| 两个智能体的模型参数冻结，Reflector 根据执行证据修订操作指南 | 论文 §3.1–3.4 和项目页支持。短期工作记忆保留进度与轨迹，长期经验记忆供任务后诊断参考。 |
| 四轮改进使成功率由 59.2% 升至 82.4% | 论文 §4.4 确认 RoboTwin 2.0 C2R 的首末值。差值为 23.2 个百分点。 |
| 同底座、零任务示教的 RoboDawn 成功率为 53.2% | 论文表 1 确认，使用 GPT-6 Astra。表中 RoboDawn 单任务示教的另一组结果为 73.6%。 |
| Piper 完成 29/30 次 | 论文 §4.1、表 5 与项目页一致。三项桌面任务各测 10 次。 |
| 短期记忆影响最大 | 在论文表 6 的 RoboSPA-Long L5 单项消融中成立。去除短期记忆后成功率下降 27.4 个百分点。 |

作者在论文结尾把跨任务、跨机器人形态的经验迁移和执行／反思效率列为后续工作。本次核查覆盖公开实验口径，独立复现与实际运行成本待验证。

## 发布日期口径

微信公众号与青稞社区同题网页分别标注 2026-11-25 和 2026-11-23。本次按用户提供的微信原页日期登记。[青稞社区同题网页](https://qingkeai.online/blog/Embodied-Harness)

## 关联连接

- [[news/2026-11-25-embodied-harness-robot-manipulation|Embodied-Harness 新闻速记]]
- [[robotics-embodied-ai/00-source-capture-index|具身智能来源抽取索引]]
- [[_syntheses/bilibili-harness-vla-deep-dive-2026-08-14|Harness VLA 记忆增强执行框架]]
