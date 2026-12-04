---
title: Embodied-Harness｜机器人如何用失败轨迹改进下一轮操作
type: news-summary
date_created: 2026-12-01
last_updated: 2026-12-01
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-807-rsi-embodied-harness-59-2-82-4.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-808-embodied-harness-towards-recursive-self-improvement-for-robotic-manipulation.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-809-embodied-harness-official-project-page.md
tags: [industry/robotics-embodied-ai, robot-learning, harness-engineering, rsi]
status: active
---

# Embodied-Harness｜机器人如何用失败轨迹改进下一轮操作

> [!summary]
> 浙大和华中科技大学的团队让 Actor 执行操作，Reflector 根据轨迹和结果修订下一轮操作指南，两个模型的参数保持冻结。作者报告，RoboTwin 2.0 C2R 仿真成功率由 59.2% 升至 82.4%。另有 Piper 机械臂的三项真机测试，共成功 29 次／30 次。

## 来源与入库状态

- 微信公众号「青稞Robotics」发布于北京时间 2026-11-25 10:05，以微信原页时间字段核对。青稞社区的同题网页标注 2026-11-23。[微信原文](https://mp.weixin.qq.com/s/B7Vnk7Kt8OArNwY0gHzwwQ) · [青稞社区同题网页](https://qingkeai.online/blog/Embodied-Harness)
- 2026-12-01 用 Defuddle 提取正文，保留原图外链。主要结果对照论文 v2 和作者项目页。出处、版本和核查范围见 [[_sources/wechat-embodied-harness-robot-manipulation|来源卡]]。

## 文章要点

1. **执行时记录进度。** Actor 查看画面、机械臂状态和当前操作指南，每步发出一项控制指令。短期记忆同时保存已完成的子目标和可逐步回查的观测、动作与反馈。
2. **结束后回看具体步骤。** Reflector 用本轮轨迹定位偏差，参考任务历史和从相关任务积累的经验，把诊断转成带适用条件的操作建议。例如，搬运时碰到障碍，则给下一轮增加横移前的净空检查。
3. **验证改过的指南。** 下一轮沿用相同模型参数，使用经修订的操作指南。新轨迹可以检验前一轮的偏差是否重现，以及改动是否引入了新的错误。

## 核对过的结果

| 评测 | 作者报告 | 口径 |
| --- | --- | --- |
| RoboTwin 2.0 C2R | 59.2% → 82.4%，增加 23.2 个百分点 | 仿真，同一方法第 0 至第 4 轮；论文表 1 另列同底座、零任务示教的 RoboDawn 53.2% |
| RoboSPA | 综合成功率 76.7%；L5 空间推理 94.0%；L5 长程任务成功率 59.5%、进度分数 74.9% | 仿真；进度分数衡量任务部分完成程度 |
| RMBench | 94.4% 成功率 | 仿真，9 项依赖记忆的任务 |
| Piper 真机 | 29/30，平均 96.7% | 字母排列 9/10，方块放置与堆叠各 10/10 |

数据见论文 §4、表 1–6 及作者项目页。零任务示教仍允许反思模块利用自己的交互轨迹。长程任务消融中，去掉短期工作记忆后，成功率从 59.5% 降至 32.1%，是该表中降幅最大的一项。[论文 v2](https://arxiv.org/html/2611.27689v2) · [作者项目页](https://embodied-harness.github.io/)

## 判断与跟踪问题

逐轮保存操作指南与对应轨迹，可以追溯哪条规则带来改善。迁移到新任务或不同机械臂后的收益仍待验证，真机试验的任务和次数也有限。

1. 固定底座和控制接口，在未参与修订的任务、物体或初始布局上比较原版与新版。收益能保留多少？
2. 操作指南的每次修订会增加多少推理时间与调用成本？端到端节拍和人工接管次数是否同步改善？

## 关联连接

- [[_sources/wechat-embodied-harness-robot-manipulation|文章来源卡与原始证据]]
- [[robotics-embodied-ai/00-index|机器人（具身智能）研究入口]]
- [[robotics-embodied-ai/research-notes/gpt-6-astra-open-robot-control-reproduction-2026-09-30|RoboDawn 与机器人控制项目调研]]
- [[news/2026-07-14-harness-engineering-self-improvement-deep-dive|Harness Engineering 与递归自我改进]]
