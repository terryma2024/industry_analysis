---
source_id: "SRC-robotics-807"
title: "把 RSI 引入机器人操作！浙大提出 Embodied-Harness：四轮改进让成功率从 59.2% 升至 82.4%"
source_type: "wechat_article"
publisher: "青稞Robotics"
source_date: "2026-11-25"
url: "https://mp.weixin.qq.com/s/B7Vnk7Kt8OArNwY0gHzwwQ"
evidence_grade: "C"
capture_method: "defuddle"
captured_at: "2026-12-01T07:17:54+00:00"
tags:
  - raw/source
  - source-type/wechat-article
  - evidence/c
aliases:
  - SRC-robotics-807
---
# 把 RSI 引入机器人操作！浙大提出 Embodied-Harness：四轮改进让成功率从 59.2% 升至 82.4%

青稞Robotics

在小说阅读器读本章

去阅读

[![图片](https://mmbiz.qpic.cn/sz_mmbiz_gif/HrMQ8SF1ApffkP5KkRLkvzIrjnYVVjxcNicLREjpjcibVlfRTh08xMPoqpeJhdibvNCDEq2MQuBSY6Cyaup5KXCJA/640?wx_fmt=gif&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1&wx_co=1)](https://mp.weixin.qq.com/mp/appmsgalbum?__biz=MzI1MzEwMzIwOQ==&action=getalbum&album_id=3475098552496275465#wechat_redirect)

*主页：http://qingkeai.online/*

---

> *青稞社区为科研人员提供成果宣传支持，如有优秀研究成果分享推广，投稿联系：aiFreeCode*

![Embodied-Harness 研究总览](https://mmbiz.qpic.cn/mmbiz_jpg/gkMZiajaylicuqCsazXqiaWEFDBOhUEicyqlFTHBfticGv2lRGqkYgPl7rO35nFXBf3j5XialYv1pZ6iav0PQqmRW9hb8AJcFppHchgFYBOuMUc7u0/640?wx_fmt=other&from=appmsg)

Embodied-Harness 研究总览

*图 1｜左图展示 Actor 与 Reflector 如何借助记忆协作；中图记录电池操作从初次失手到两轮改进后成功的过程；右图对比三个仿真基准的成功率。取自论文首页图 1。*

一个视觉语言模型已经能看懂桌面、拆解指令，也能调用工具控制机械臂。可一项任务做过五遍，第五遍究竟能从前四遍得到什么？如果系统只保留最终的成功或失败，抓取时的姿态、两只手臂的动作顺序、某个未经确认的中间状态，都会随着这一轮结束而丢失。下一次尝试依然要从同一套操作指导出发。

浙江大学与华中科技大学的研究团队把改进的对象放在了模型外部。他们提出的 **Embodied-Harness** 由两个智能体协作： **Actor** 在任务进行中控制机器人， **Reflector** 在一轮执行结束后分析轨迹。两者通过记忆和操作指导交换信息。上一轮的执行记录经过诊断和整理，能改变下一轮 Actor 选择动作时所依据的条件，整个过程无需更新模型参数。

```
论文：Embodied-Harness: Towards Recursive Self-Improvement for Robotic Manipulation  
链接：https://arxiv.org/abs/2611.27689) 
项目主页：https://embodied-harness.github.io/
作者：Zhenxuan Fan, Zhuoya Wang, Yuqian Yuan, Wenqiao Zhang, Juncheng Li, Jun Xiao, Siliang Tang, Yueting Zhuang  
研究机构：浙江大学、华中科技大学
```

这就是团队在机器人操作中探索的 **递归自我改进（Recursive Self-Improvement，简称 RSI）** 。理解这里的 RSI，先看每轮究竟改了什么。论文中的 *harness* 包括模型可调用的控制接口，以及模型使用这些接口时遵循的操作指导。控制接口提供移动、旋转等能力；逐轮更新的是操作指导，具体到何时发出指令、执行前要检查哪些条件。Actor 和 Reflector 的模型参数在整个过程中保持冻结。

![Embodied-Harness 的双智能体框架与三项核心机制](https://mmbiz.qpic.cn/mmbiz_jpg/gkMZiajaylicvObz2C4Z6AqDviax987zJ1xmaxCT2ErqsElAKm3XcBzbibDumF83bmtwwpqZcQM1Oqp9ibOZicN2ZRBWHIeaNjPBJrUJML546v5b4/640?wx_fmt=other&from=appmsg)

Embodied-Harness 的双智能体框架与三项核心机制

*图 2｜沿上排从左到右，可以看到任务执行、分层记忆和基于证据的反思。下排从右往左展示诊断如何转化为新版操作指导，送回下一轮执行。取自论文图 2。*

## 两个智能体，在两个时间尺度上工作

Actor 每次只决定当前这一步。它同时读取任务指令、相机观测、机械臂自身状态、本轮工作记忆和当前版本的 harness，从控制接口中选择平移、旋转、调整朝向、开合夹爪或回到初始位姿等指令，并给出参数。涉及末端运动时，控制系统把参数转换为目标位姿，通过逆运动学求出关节配置，再规划机械臂的运动轨迹。

动作执行后，Actor 会看到新画面、机器人状态和执行反馈。它据此更新进度，再决定下一步。系统也把这一时刻的观测、状态、动作和反馈按顺序记下来。一轮任务结束时，这段记录有两个用途：执行时，Actor 靠它跟踪现场变化；执行后，Reflector 可以回到具体步骤，检查原定目标和实际结果从哪里开始分开。

两个角色因此各有一项明确的工作。Actor 要回答“根据现在的状态，下一步怎么做”；Reflector 拿到整段轨迹后，要判断“哪些操作值得在下一次尝试中调整”。连接这两个时间尺度的第一项设计，就是记忆。

## 分层记忆：当前进度怎么记，历史经验怎么用

Embodied-Harness 将记忆分为两层： **短期工作记忆** 帮助 Actor 跟踪当前任务， **长期经验记忆** 则为 Reflector 提供以往尝试中积累的经验。

一次操作可能持续几十轮交互。为了让 Actor 随时知道任务做到了哪一步，短期工作记忆同时保留 **进度摘要** 和 **详细执行记录** 。进度摘要随动作更新，记下已经完成的子目标、尚待执行的操作、环境变化，以及后续仍需遵守的约束。

详细执行记录则按时间顺序保存视觉观测、机械臂状态、动作指令和执行反馈。Actor 可以据此调整当前动作；任务结束后，Reflector 也能沿着记录回看偏差最早出现在哪一步。

长期经验记忆跨多次尝试保留，并进一步分为 **任务专属记忆** 和 **跨任务记忆** 。

前者按任务保存执行结果、错误诊断和相应的改进建议。同一任务再次出现偏差时，Reflector 可以对照之前的记录，判断问题是否重现、上次的建议是否奏效。

后者从这些记录中提炼可复用的操作经验，例如如何定位目标、控制接触姿态、协调双臂动作，或在操作失败后恢复。这样，在分析新的相关任务时，Reflector 也能参考机器人此前积累的经验。

## 基于证据的反思：用什么来判断一次失误

反思最难的一步是归因。物体最终偏离目标位置，既可能是模型一开始认错了目标，也可能是移动途中发生碰撞。两者在最后一帧看起来相似，对下一次操作的要求却完全不同。

Reflector 在每轮结束后接收五项输入： **任务指令、完整执行轨迹、任务结果、当前 harness，以及长期经验记忆** 。任务指令给出了目标，当前 harness 记录了 Actor 当时遵循的操作指导，轨迹则保留了实际发生的动作和反馈。把这几项并排检查，才有依据判断哪一步偏离预期。历史经验可以帮助辨认反复出现的问题，具体诊断仍要落到本轮观测上。

团队为诊断规定了五个互斥类别。 **每条反思结果归入其中一类** ，以明确后续该修正哪一方面的操作。

| 诊断类别 | Reflector 检查的内容 |
| --- | --- |
| 接触与姿态控制 | 抓取构型、接触位置、夹爪开合和物体朝向 |
| 运动与协调 | 运动路径、动作时序以及双臂之间的配合 |
| 任务流程与完成条件 | 规定步骤是否漏做，执行限制和结束条件是否满足 |
| 空间定位 | 目标物体、相对位置或操作坐标是否判断正确 |
| 状态跟踪与恢复 | 是否确认动作结果，是否及时发现异常并作出调整 |

## RSI 如何运转：从本轮执行证据到下一版 harness

诊断解释了刚才发生的偏差，Actor 下一轮需要的则是可执行的指导。两者之间还有一步转换：系统根据诊断、现有 harness 和累积经验，确定 **需要调整哪项操作、这项调整在什么条件下适用** ，形成候选指导。

例如，轨迹若显示碰撞发生在转移途中，那么建议就可以具体到“横移前检查抬升高度”。到了下一轮，Actor 能在发出横向移动指令前用上这条信息。

候选指导随后与现有操作知识整合。已有经验中有效的部分继续保留，需要补充条件的指导加以修订；新旧建议出现冲突时，系统参考累积的执行证据进行调整。

这样，任务结束后保存下来的既有可回查的历史经验，也有已经纳入 harness、将直接参与下一轮决策的指导。两者用途不同： **经验记忆供 Reflector 查阅，更新后的 harness 供 Actor 执行。**

RSI 中的“递归”，体现在相邻两轮之间。第一轮结束后，Reflector 依据初始指南下的轨迹提出修改；第二轮开始时，Actor 已经按修订过的指南行动。

于是，第二轮留下的轨迹也记录了那次修改的实际效果：原先的偏差是否再次出现，新增的操作条件是否合适。系统用这批新证据继续修订当前版本。 **上一轮改过的 harness，正是下一轮接受检验、继续改进的对象。**

## 主实验：从仿真基准到真实机械臂

### RoboTwin 2.0 C2R｜环境变了，操作还能做成吗？

RoboTwin 2.0 的 Clean-to-Randomized（C2R）设置用 50 项任务考察机器人在随机化环境中的操作能力。Embodied-Harness 在零任务演示条件下取得 **82.4%** 的总体成功率。

作为对照，同样使用 GPT-6 Astra、同样不给任务演示的 RoboDawn 为 **53.2%** ，两者相差 **29.2 个百分点** 。

![RoboTwin 2.0 C2R 成功率对比](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylicsXOvvkRIdRatUYdicvBmV05jLIpJCgXickr6owfjCX4H1SyMtkeBkWsImE6MTmROhibun5t7M9FqFUmubscqqu3ZPA4JXlh6tkOQ/640?wx_fmt=png&from=appmsg)

RoboTwin 2.0 C2R 成功率对比

*表 1｜RoboTwin 2.0 C2R 成功率对比。Shots 列标明各方法使用的任务演示数量。取自论文表 1。*

### RoboSPA-Spatial｜细粒度空间推理

RoboSPA 的空间推理部分包含 24 项任务，要求机器人根据指令辨认目标及其空间关系，并把判断落实到动作上。在最高难度 L5，Embodied-Harness 的平均成功率为 **94.0%** ，高于 RoboDawn 的 **65.6%** ，在五类空间任务上均取得最高成功率。把测试范围扩展到 L1 至 L5，Embodied-Harness 在各档难度的成功率都保持在 **94% 至 99%** 之间。

![RoboSPA-Spatial 在 L5 的分项成功率](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylicsbzP1vZFBSYaCc9BIwZZBlHceQGTIWPDasDQ2MID6K87iajHqW4vD5EuEp3n3c9gYfj0gdtNc0a7JBSFGib7S7MB7tmOzB8btFw/640?wx_fmt=png&from=appmsg)

RoboSPA-Spatial 在 L5 的分项成功率

*表 2｜RoboSPA-Spatial 在 L5 的分项成功率。最后一列为五类空间推理任务的平均成绩。取自论文表 2。*

![RoboSPA 五个难度等级的细粒度空间推理成功率](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylicsCxavEymxZblKEibtxPwg3AaPaZdEQ05JzNDyYVHqz7EWiarJ7BWibFRBpsZmVxR9C6pLjIuMmicQwxT19OXAlibK8IYv2IRuErnkw/640?wx_fmt=png&from=appmsg)

RoboSPA 五个难度等级的细粒度空间推理成功率

*图 3｜RoboSPA-Spatial 的五档难度。横轴从 L1 到 L5，纵轴为成功率。取自论文图 3。*

### RoboSPA-Long｜长程流程规划

RoboSPA-Long 的 32 项任务要求机械臂按顺序完成多个相互依赖的步骤。为区分“完整做完”和“中途推进了多少”，论文同时报告成功率和进度分数。

在 L5，Embodied-Harness 的 **成功率为 59.5%，进度分数为 74.9%** ；RoboDawn 两项分别为 41.4% 和 56.4%，相差 **18.1 和 18.5 个百分点** 。结合空间推理和长程流程规划两部分，论文报告的 RoboSPA 综合成功率为 **76.7%** 。

![RoboSPA-Long 在 L5 的分项结果](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylictZv2rmiaChwdYgWSibPC5icm8CN70cuREsrXZAWqQIaacdBWaz8Ws0OkstvzA8GYau22QGmovH8YyEAtOAMJYAuYbmRuYNkrGJEM/640?wx_fmt=png&from=appmsg)

RoboSPA-Long 在 L5 的分项结果

*表 3｜RoboSPA-Long 在 L5 的分项结果。左半表为成功率（SR），右半表为进度分数（PS）。取自论文表 3。*

### RMBench｜依赖记忆的操作

RMBench 的九项任务考察机器人能否保留早先观察到的信息，在后续操作中准确调用。每项任务测试 20 次，Embodied-Harness 的平均成功率为 **94.4%** ，高于 MaP-WAM 的 **83.3%** 和 RoboDawn 的 **62.8%** 。分任务看，系统在电池尝试、放回方块等任务上达到 100%，在盖方块和按按钮上均为 85%。

![RMBench 九项记忆任务的成功率](https://mmbiz.qpic.cn/mmbiz_png/gkMZiajaylict9f9aP1k4aVQOpFrjeh0ScZF0IBfLq9fQ6o26ibqpA54FkJeFAv8VG3A2ZBfLiaS2niceU9e1HQDTHUpxD76zlJQa8W1OrXiaWTZU/640?wx_fmt=png&from=appmsg)

RMBench 九项记忆任务的成功率

*表 4｜RMBench 九项记忆任务的成功率。每行对应一项任务，底行为各方法的平均成绩。取自论文表 4。*

### 真机实验｜Piper 机械臂 30 次尝试成功 29 次

团队最后将系统部署到 Piper 机械臂上，测试字母排列、方块放置和方块堆叠。每项各做 10 次，Embodied-Harness 分别成功 **9 次、10 次和 10 次** ，平均成功率为 **96.7%** 。同组对照中，π₀.₅ 分别成功 4 次、5 次和 3 次，平均为 40.0%。

![Piper 机械臂在字母排列、方块放置和方块堆叠上的成功率，每项测试 10 次](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylicvTQrv6JqfO2FhKnlicn4ZFQ9UYhPlBGPnuJUgZmS1De6tCwaqmFuctZroHEtHL7H52gdcA5icdaWWe8LVtxMLalvI6Hwhh96W1k/640?wx_fmt=png&from=appmsg)

Piper 机械臂在字母排列、方块放置和方块堆叠上的成功率，每项测试 10 次

*表 5｜Piper 机械臂在字母排列、方块放置和方块堆叠上的成功率，每项测试 10 次。取自论文表 5。*

![Piper 机械臂执行三项真实操作任务](https://mmbiz.qpic.cn/sz_mmbiz_png/gkMZiajaylictlibkOExaJtSr5ZI4Uy4VicoXfOXNxKgV0zYUMbHTQOsl3lhUFzyEtG2WUSIM0PAQZu8V1GURPq3G8291oMdgmkxIibmnIhZibg54/640?wx_fmt=png&from=appmsg)

Piper 机械臂执行三项真实操作任务

*图 4｜真实机械臂上的字母排列、方块放置和方块堆叠。取自论文图 4。*

## 长程操作，最怕忘了做到哪一步

团队选取 RoboSPA 最高难度的长程任务，每次从完整系统中去掉一个组件。除成功率外，这里还报告进度分数，用来衡量没有全部做完的尝试推进到了什么程度。

| RoboSPA 长程任务（L5） | 成功率 | 进度分数 |
| --- | --- | --- |
| 完整系统 | **59.5%** | **74.9%** |
| 去掉短期工作记忆 | 32.1% | 49.5% |
| 去掉 Reflector | 43.0% | 61.2% |
| 去掉长期经验记忆 | 48.5% | 65.6% |
| 去掉反思时的证据支撑 | 52.3% | 67.9% |

*数据来自论文表 6。*

短期工作记忆带来的差异最大。移除它，成功率下降 **27.4 个百分点** ，进度分数也下降 **25.4 个百分点** 。这说明在连续多步操作中，跟踪子目标和近期执行历史，直接关系到系统能把任务推进多远。

反思相关的对照则回答了两个更细的问题。保留 Reflector、去掉长期经验后，成功率降到 48.5%，可见只复盘眼前这一轮，会损失一部分跨轮次积累的收益。保留反思机制、去掉执行证据支撑，成功率为 52.3%。这也呼应了方法中的设计：历史记录帮助辨认重复问题，本轮证据帮助定位当前偏差。

## 同一套框架，闭源和开源模型表现如何？

团队在 RoboSPA-Long 的 L5 任务上测试了七种底座模型。按论文图 5(a) 的分组，三种闭源模型在中等推理强度下的成功率分别为 **GPT-6 Astra 59.5%、Claude-Opus-5.5 36.4%、Gemini-4-Argon 32.7%** 。

四种开源模型中， **Qwen3.8-Max** 成绩最好，中等推理强度下成功率为 **29.0%** ，进度分数为 **50.4%** 。

其后是 Kimi-K3.1-Pro（高推理强度，成功率 27.2%）、GLM-5.3-Flash（高，14.6%）和 DeepSeek-V4.1-Flash（高，12.2%）。

这组测试里，三种闭源模型的成功率和进度分数均高于四种开源模型，但差距因模型而异。同取中等推理强度，Gemini-4-Argon 的成功率比 Qwen3.8-Max 高 **3.7 个百分点** ，两者的进度分数也很接近（51.3% 和 50.4%）；换成 GPT-6 Astra，与 Qwen3.8-Max 的成功率差距则达到 **30.5 个百分点** 。

![七种视觉语言模型在 RoboSPA-Long 上的成功率与进度分数](https://mmbiz.qpic.cn/mmbiz_png/gkMZiajaylicu4vQjJwd4GjRAWCfjYib9YOFI0jA1g8VNgUHezRRvRaFaq7DdWOJq7H9LLlODOngBK4F4nX6BUfLwosVYemudVAU4k8iccduxaQ/640?wx_fmt=png&from=appmsg)

七种视觉语言模型在 RoboSPA-Long 上的成功率与进度分数

*图 5｜七种底座模型，共九组设置。每组两根柱分别表示成功率（SR）和进度分数（PS），模型名后的括号标明推理强度。取自论文图 5(a)。*

单看 GPT-6 Astra，低、中、高三档推理强度的成功率分别为 **61.1%、59.5% 和 61.0%** ，相差最多 1.6 个百分点。低档的成功率最高，高档的进度分数最高（75.5%）。在这组长程任务中，提高推理强度没有带来稳定增益，更换底座模型对应的成绩差距更大。

## 四轮 RSI 带来了多少提升？

上面的主结果衡量最终版本的表现。团队还保留了初始版本和四轮改进的中间结果，用来观察操作指南逐次更新后，成功率怎样变化。在 RoboTwin 2.0 C2R 上，五个版本的成功率依次为 **59.2%、71.8%、78.6%、81.0% 和 82.4%** 。第一轮增加 12.6 个百分点，贡献了总提升的一半以上。

![四组仿真评测从初始版本到第四轮的成功率](https://mmbiz.qpic.cn/mmbiz_png/gkMZiajaylicswzibF5uiaGSYg5SdPl0hwXmEhkOiaRryyZkGcuibdhpok6qKlU6rpoGR941W44vMBwVuNXAL8s5qNlVsEvkuAlvDPHQ4Nk7NGDbg/640?wx_fmt=png&from=appmsg)

四组仿真评测从初始版本到第四轮的成功率

*图 6｜随着 harness 更新，RoboSPA-Spatial 从 78.2% 升至 94.0%，RoboSPA-Long 从 43.0% 升至 59.5%，RMBench 从 71.7% 升至 94.4%。取自论文图 5(b)。*

## Reflector 最常发现哪类问题？

团队将每条反思结果归入一个操作类别。 **接触与姿态控制占 34.5%** ，是占比最大的一类。细分到具体动作，仅接触深度就占全部反思结果的 14.7%，抓取位置占 10.5%。运动与协调占 22.7%，其中路径间隙占全部结果的 10.1%。

![Reflector 的诊断结果在五类操作问题及其子类中的分布](https://mmbiz.qpic.cn/mmbiz_png/gkMZiajaylicskS89VpTPW4Q1c0tGrLMsiapiaF7Hvut9Ioqyz6DL9qiakr6eicqTsLiaeTZSwPBK6I2FnKHWHJb7XyEB4m9H4dLnTGDXT0dbceCrM/640?wx_fmt=png&from=appmsg)

Reflector 的诊断结果在五类操作问题及其子类中的分布

*图 7｜内圈展示五类反思结果，外圈展开对应的细分问题。百分比均以全部反思结果为分母。取自论文图 6。*

任务流程与完成条件也占到 **21.8%** ，与运动协调类接近。这部分诊断关注机器人是否遵守了规定步骤、是否满足成功条件，以及何时应该停下。其余结果分别涉及状态跟踪与恢复（10.9%）和空间定位（10.1%）。

Embodied-Harness 把机器人的一次执行变成了两份可继续使用的东西：一段能追溯到具体动作的证据，以及一版可以交给下一次执行的操作指导。

对研究机器人智能体的人来说，这也提供了一个观察性能变化的窗口：除了看成功率，还可以检查系统究竟改了哪条指导，以及新轨迹里同类偏差有没有再次出现。

四轮实验检验了反复修订指南的收益。经验的适用范围仍有待进一步测量，尤其是换任务、换机械臂后，原有指导中有多少可以直接沿用。跨任务、跨机器人形态的迁移，以及执行与反思的计算开销，也是团队接下来计划研究的问题。

## 总结

Embodied-Harness 将递归自我改进（RSI）引入机器人操作。Actor 执行任务并记录现场反馈，Reflector 根据这些证据定位失误、修订操作指南，下一轮执行再检验修改是否有效。

在底层模型参数保持冻结的情况下，四轮改进使 RoboTwin 2.0 C2R 的成功率从 **59.2% 提升至 82.4%** 。在三项真机任务中，Piper 机械臂也完成了 **30 次尝试中的 29 次** 。

这项工作的意义，在于为具身智能提供了一条 **从物理交互中持续改进** 的路径。一次抓取失误、一处动作偏差，都可以通过执行记录追溯到具体环节，转化为下一次操作时能用上的经验。

由此，衡量机器人能力也多了一个维度：除了看它今天能完成多少任务，还要看它能否利用今天的经历，在下一次判断得更准、做得更好。 **让机器人具备从自身实践中积累和检验经验的能力，是具身智能走向长期自主运行的重要一步。**

## 作者介绍

**范振璇（Zhenxuan Fan）** ，浙江大学2025级硕士研究生，研究方向包括具身智能、多模态大模型。作为第一作者或共同第一作者在EMNLP，AAAI，ACL等人工智能顶会发表多篇文章，曾获CVPR 2026具身智能（Embodied AI）Workshop ManipArena竞赛冠军，担任人工智能顶级学术会议审稿人，曾在多家头部具身智能公司进行基座模型预训练、后训练等研究性实习工作。

个人主页： https://fanzhenxuan.github.io

**往期推荐**

*[GPT-6 Astra 之后！Agentic Robotics：机器人如何走向持续自主？](https://mp.weixin.qq.com/s?__biz=Mzg5MDkwOTA0Mw==&mid=2247489746&idx=1&sn=36b46bdf4e846e9e39b84cbcf7e3c0de&scene=21#wechat_redirect)*

*[EMNLP 2026 Oral｜机器人会抓会放，就真的会推理吗？RoboSPA 给 VLA 出了一套“逐级加难”的试卷](https://mp.weixin.qq.com/s?__biz=Mzg5MDkwOTA0Mw==&mid=2247488920&idx=1&sn=8e9b3a3649fb0758f154793450c367cc&scene=21#wechat_redirect)*

*[Physical RSI ：机器人递归自我改进的 L0–L5 框架](https://mp.weixin.qq.com/s?__biz=Mzg5MDkwOTA0Mw==&mid=2247489672&idx=1&sn=f8443073acbf23e782cec480e7cfd06f&scene=21#wechat_redirect)*

*[机器人想要学会全身操作，先从改变人类示教开始](https://mp.weixin.qq.com/s?__biz=Mzg5MDkwOTA0Mw==&mid=2247489703&idx=1&sn=10af35c2fe799296be75a699a8d0ae4d&scene=21#wechat_redirect)*

---

都看到这了，点个关注再走吧🧐～

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过
