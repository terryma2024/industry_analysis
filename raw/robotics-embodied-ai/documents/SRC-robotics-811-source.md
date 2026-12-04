---
source_id: "SRC-robotics-811"
title: "深度｜被低估的仿真为什么“卷土重来”"
source_type: "wechat_article"
publisher: "具身纪元 / Sue&Marilyn"
source_date: "2026-12-03"
url: "https://mp.weixin.qq.com/s/pgPyuAB3yaYDZCWeP8pCLQ"
evidence_grade: "B"
capture_method: "defuddle"
captured_at: "2026-12-04T01:14:15+00:00"
tags:
  - raw/source
  - source-type/wechat-article
  - evidence/b
aliases:
  - SRC-robotics-811
---
# 深度｜被低估的仿真为什么“卷土重来”

Sue&Marilyn Sue&Marilyn 具身纪元

在小说阅读器读本章

去阅读

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1ZAS1fYyKo4yCuZzdURX0QG07u9RQ69wA3KAbFia9WTTpqHvVL3qjGLqn4EQ4dx6ictI03GI0YefoLm3ScEHib1hmPSkMXs6Lg0k/640?from=appmsg)

长文预警～预计阅读10min

Astra 发布，展现了一项根据视觉信息生成建模代码、在三维软件中搭建和修改场景的能力。

**蝴蝶效应就此展开，** **两种研究范式走到了聚光灯下：**

𝗖𝗹𝗲́𝗼通过 agent 在仿真中开发控制策略、生成示范，做到了打空气曲棍球、颠乒乓球、插销、六只机械臂协同叠杯子等高动态、敏捷的操作，让我们看到了 agent 驱动机器人技能开发的上限远未触顶。这背后代表的是一系列 RUA/agentic Real2Sim2Real 范式的研究，也是 CoRL 最火的话题之一。

![这张图片展示了研究成果“Cléo”的相关内容，上方是该成果的论文信息、作者、所属机构与核心结论，明确其是用于开发机器人全栈策略的机器人开发智能体，能让机器人实现快速、敏捷、精准的操作；下方左侧呈现了该智能体驱动的机械臂，右侧是其完成的空气曲棍球相关操作场景，对应文档中提及的Cléo在仿真中开发控制策略、完成打空气曲棍球等高动态敏捷操作的内容，直观体现了该研究成果的实际表现。](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1lhbBHgribI0Q0R4BBF7UMKTwgoghpGQpng8jicnhdCztfjIemBXiaRdQybblC9lx89HOj7A29RCu6Ld0NlF3CNC3FGGfU8UoQ1U/640?from=appmsg)

CMU 助理教授石冠亚也称之为第四代仿真范式，sim2real 4.0。

![](https://mmbiz.qpic.cn/mmbiz_jpg/fWaHMZicFlA1JOH1ykwubfSbdicb8uLFfBd8T1TSEicVMxibRxdftoyrpM1Rq9Grj3xiaTBlOYDTrgKGWyu10p81Ow9TFs6qB4PjcYVFw2tLM7ibY/640?from=appmsg)

石冠亚对 Sim2Real 1.0—4.0 的划分。图源：https://x.com/GuanyaShi/status/2127958681845113319

11 月底，Kyle Vedder 在《The End of Robot Learning and The Last Research Agenda》中强调了另外一条重要路径：在大规模模仿学习预训练之后 **，在物理仿真中进行 RL 后训练，再回到真实机器人。当 Astra 已经具备一定的 zero-shot 能力，仿真依然可以为模型提供继续试错、改进控制能力的环境。**

**仿真的重要性又被提上了议程。但我们想弄清楚：**

🍞

- **仿真到底为什么变得重要？变量是什么？**
- **而这次仿真被高估了吗？哪些问题没有被解决？**
- **随着训练范式发生变化，仿真的角色是什么？**
- **行业分工会因此发生怎样的变化？**

**过去一段时间，我们与物理引擎、机器人学习和具身模型领域的研究者交流，尝试刻画这段变化背后的推动力和阻力。**

在讨论之前，我先尝试厘清一下讨论的边界：仿真需要把物体及其物理行为变成可以计算的模型，并通过求解器算出交互后的变化。面向机器人时，还要把这些计算组织成可感知、可操作的环境，用于生成数据和评测，也用于模型的交互式训练。

![这是一张梳理机器人仿真技术全链路层级的结构化示意图，自上而下划分出四大核心模块。第一模块为物理世界的表征，涵盖几何表征、物理参数、物理建模与约束接触相关内容；第二模块为物理求解，包含经典求解器、神经求解器两类路径；第三模块为仿真环境搭建，涉及多物理场耦合、GPU并行计算等内容；第四模块为面向机器人的仿真应用，覆盖模型训练、效果评测、安全测试三类场景。图中箭头清晰标注出从RealWorld到Sim2Real再到RoboticsDeployment的闭环，直观呈现了从真实世界抽象建模到机器人部署落地的完整技术路径。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA1Vg5xjCicicNW0A07micUft1TAibQWLicLb3XIHPzvqgQMpjWtY4VrLY9ibxBrQ6yTaozR2Jx3BiakibPibnrLJ6qkm9dsT6ibgj8QC310k/640?from=appmsg)

## 01大模型正在改变仿真的研发方式

对于机器人研究员而言， **搭建和调试仿真环境往往不是研究本身，却是开展研究之前不得不完成的工作** 。

举例来说，过去，一个研究员想在仿真中训练夹爪抓取杯子，往往要先成为半个仿真工程师。

三维模型导入之后，网格 *（组成模型表面的面片）* 是否合格、碰撞体 *（用于判断接触的几何形状）* 怎样生成，都可能影响后续训练。

比如，杯子看起来有把手，但如果用单个凸包作为碰撞体，把手中间的孔就会被填上，夹爪也就无法穿过去。为了保留这个孔，研究者需要在凸分解（用多个凸块拼出复杂形状）、SDF（用到表面的距离表示形状）等方案之间做选择， **反复调试接触效果和运行速度** 。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA30L18BKvsogNVwoictoicnojiaxa7lzVPDBkSejO9xCV6JC22jtAk0SGficEmAgFr5icQEAhHHxzDWnjH7VdcTyEl2TBibuEfDrO2Kc/640?from=appmsg)

左：完整网格与简化网格。右：凸包、凸分解、包围球与包围盒。原图来源：NVIDIA Omni Physics 文档；AI 辅助拼图与中文标注。

而现在，研究者只需要向大模型“许愿”，描述要完成的任务，以及对速度和接触精度的要求，agent 则处理资产、配置环境，通过运行结果不断修改。过去需要专门学习仿真工具才能开展的工作，现在更多机器人研究者也可以尝试了。

进一步，agent 也可以根据真实的场景、照片，调用仿真工具来重建 sim 资产，这也是 Real2Worlds2Real 等研究的基础。在这项工作中，agent 根据图像或视频重建数字孪生，再通过渲染和交互测试检查结果，修改物体几何或物理参数，并生成用于训练的场景变体。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA0wXicIHicohJks1X4WkWmibSkB2LRCBx4uJywk0jwwCQtba9daHeyERa1aosFhib0GPpN9tHzNVULC9941YX00jb6INoHnzsW83cw/640?from=appmsg)

Convex Hull（凸包），可以理解为用一个最小的凸形外壳将整个物体包裹起来，就像用橡皮筋围住一个不规则物体；在物理仿真中Convex可以简化碰撞几何，大幅提高碰撞检测效率。但缺点是丢失物体的凹陷、孔洞等几何细节。比如一个带把手的杯子，如果使用单个 Convex Hull 表示，把手中间的孔洞就会被填平。因此，对于穿孔、拧螺丝、精密装配等任务，通常需要更精细的碰撞几何，例如 Convex Decomposition（凸分解）或 SDF

早期，Genesis 创始团队提出的 RoboGen 利用大模型自动生成任务、场景和奖励函数。如今，Astra 所代表的新一代模型能够通过 Coding、Reasoning 和 Tool Use 更自主地构建和调试仿真环境，过去依赖大量专业知识和人工操作的工作，正在逐渐被自动化。

![](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA2g5mpsFQicVibYYjY5gWBpbmyuXQjcTEDBGEoPtQvLL7m1ZpldpUMXmDP2znKQDWgj2Ju2zaibh7YBmSxVcvCg52PkCkhgGgVv8g/640?from=appmsg)

URDF Studio生成的可交互的厨房仿真环境

在已经被定义清楚的问题上，大模型已经能发挥很多作用，而且涉及仿真的不同层次。

前面提到的资产处理属于环境搭建，Genesis AI 联合创始人乔怿凌还谈到，模型可以根据任务安排场景中的物体，编写成功条件和奖励，并检查生成的环境有没有问题；agent 也可以直接在仿真中操作，产生供后续训练使用的示范。任务需要特殊功能时，模型还能补充相应的逻辑。

光轮在访谈中提到，软管的物理参数需要根据真实运动校准，agent 可以辅助搜索，让仿真中的响应逐渐接近实物。

这种帮助也延伸到了底层计算。Isaac Lab 的章正宇提到，针对某类物理问题，模型可以利用方程的特定结构，优化求解器中的算子和 CUDA Kernel（在 GPU 上执行的计算函数）。研究员明确优化目标、给出实验方案后，agent 就可以承担实现、调试和运行实验的工作。

Genesis 团队也在尝试让模型生成任务的成功条件，并检查环境中的错误。对 RL 而言，如果奖励规则留下漏洞，策略就可能学会利用漏洞，而没有完成研究员期望的操作。

| 仿真环节 | 大模型的作用 | 尚未解决的问题 | 重要性 |
| --- | --- | --- | --- |
| 场景生成 | 自然语言生成场景、代码化环境 | 任务分布与环境有效性 | 中 |
| 几何重建 | 生成、重建、修复 Mesh | 精细接触几何的准确性 | 中 |
| 碰撞体选择 | 自动选择凸包、凸分解、SDF | 复杂接触的精度与效率 | 中 |
| 物理参数与建模 | 提供物理先验、辅助数学建模 | 真实物理参数辨识、复杂物理表征 | 极高 |
| Solver 开发 | 代码生成、Debug、Kernel 优化 | 求解器的通用性、收敛性、多物理场耦合 | 极高 |
| Framework & Infra | 自动化配置、工程开发与性能优化 | 从单个 Demo 到规模化系统 | 极高 |
| Environment & Feedback | 生成任务、Reward、Verifier、QA | 有效任务分布、反馈准确性 | 极高 |
| RL Research | 实验执行与代码实现 | 新算法、新训练范式的设计 | 高，但属于下游研究 |

## 02大模型依旧无法解决的是仿真在物理建模上的瓶颈

但 AI 首先解决的是仿真的可及性（Accessibility），而不是物理世界本身的可计算性（Computability）。

Cléo 在局限性讨论中提到，绳子和纸张的形变仍然很难准确模拟，在仿真中有效的策略到了真机上可能就不再适用。 **agent 能够自动搭建和迭代环境，但能解决什么任务，仍然受限于仿真的物理表达能力** 。

随着基座模型能力增强，sim-to-real 的 gap 好像变得不再那么重要，因为模型能理解这种差距，并调整在真实世界中的操作方式。 **但基座模型本身也需要更好的仿真器去提升自己的能力上限。这时，仿真器的物理保真度就成为了训练的瓶颈。**

章正宇也提到，大模型已经学到了大量视觉信息，可以把场景重建得很像，但训练数据中关于摩擦、材料刚度等物理属性的信息有限，这些参数还需要进一步校准和验证。

以绳子为例，一张静态图片无法直接告诉我们它的刚度和阻尼，也无法告诉我们应该用多少段几何体来表示它。即使有运动视频，物理参数也未必能够被唯一确定：不同参数组合可能产生相近的运动，而换一种施力方式之后，差异才会显现。

| ![这是Visual Real2Sim仿真系统的操作界面，背景为实景拍摄的厨房台面场景，台面上摆放着果蔬、盆栽、厨具、包装食品等各类日常物品。画面左侧亮橙色高亮标识的面板是属性管理栏，标注有相关参数选项，可对选中的物体进行属性调整。画面中央偏上的位置有一块醒目的亮黄色高亮区域，是当前选中的待标定仿真对象，台面前方地面处可见蓝、红两色的空间标识线，用于标定三维空间坐标系，直观呈现了从真实场景提取外观、几何与空间布局信息，搭建仿真环境的操作状态。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA2nHjsP5wVkfQSSX6935HUquFoDFtnxXPjicX5RxKNHxibofQvbRP6k2mPyiaAC7oUupvrs1rmNjeBTsHw8pddXz4fODnoEnZwU0g/640?from=appmsg)  **Visual Real2Sim** ：外观、几何与空间布局。 | ![这张图对应Visual Real2Sim相关的仿真实验内容，分为上下两个部分。上部(a)展示了机械臂操作柔性弯管的三组实拍序列画面，记录机械臂对柔性物件的施力操控过程，以此为物理建模采集真实场景数据。下部(b)是两个不同视角的三维可视化结果，通过红、绿、蓝三条不同颜色的曲线，分别标注对应不同λᵣ、ρ参数组合下柔性物件的形变形态，直观呈现刚度参数差异对柔性物件最终形状的影响，用于支撑物理参数相关的仿真建模分析。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA3Mjq0aokg4HU17C3hGYToCD4wSQTMFUEaMYKP0gBWXiaicogGFK7fzjkXnOyn6TibLbPOYkiaG7TyllmEfv1Nsw4GtsPcYPL2CdGo/640?from=appmsg)  **Physical Real2Sim** ：材料参数与交互动力学。 |
| --- | --- |

**这些物理参数可以通过真实交互来辨识，这一过程称为 System Identification（系统辨识）。但系统辨识也要求物理引擎具备足够强的表达能力。** 如果真实材料具有复杂的非线性特征，而仿真器只能通过简单的线性模型进行表达，那么无论收集多少数据，都无法仅通过参数拟合消除物理模型本身的误差。

- **从** **图形学** **到求解器** **引擎，难度在哪里？**

**这些看似基础的功能，背后实际上是计算物理和计算机图形学数十年的研究积累。**

以 UCLA 蒋陈凡夫教授、杨垠教授及其合作者在计算机图形学与物理仿真领域的一系列研究为例，仅仅是如何模拟可形变物体、如何避免物体在碰撞时发生穿透、如何实现不同材料之间的物理耦合，就涉及 MPM（物质点法：如何计算物体的形变与运动？）、IPC（增量势能接触法：如何让物体在复杂碰撞中不发生穿透？）、BFEMP（基于屏障接触的 MPM-FEM 耦合方法：如何让不同物理离散方法描述的物体正确交互？）等一系列复杂的数学与计算问题。

即使这些物理现象已经能够被数学表达，如何降低求解成本、实现不同物理系统之间的高效耦合，并进一步支持大规模并行计算，又分别衍生出了 Medial IPC、A Dynamic Duo of Finite Elements and Material Points、Gigascale MPM 等研究工作。

![](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA0vUhI2byb46Mfdibnfa3RSqh1PhcTg7FhfnNZEpAE40kRiaNfANbJJDIlXEdcxHTdlvyNnxsKYKqeWBITqSTvNHgc8bfVusAOTc/640?from=appmsg)

图源：Chenfanfu Jiang 等，The Material Point Method for Simulating Continuum Materials（SIGGRAPH 2016）。图中展示了 MPM（物质点法）在雪、沙粒、黏稠流体、材料熔融等复杂物理现象中的应用，体现了其在处理连续介质、大形变及不同材料本构行为方面的能力。

图形学研究者首先需要思考：How can I represent this physical phenomenon? 但是能够求解一个物理现象，与能够构建一个通用仿真引擎，是两件不同的事情。

![这张图将“物理演示”和“物理引擎”的核心差异进行了清晰对举，直观呼应了前文“能够求解单个物理现象，与构建通用仿真引擎是两件不同的事情”的核心观点。左侧标题为“A Physics Demo”，标注它的定位是证明某一个物理现象可以被模拟，对应要点包括特定物体、特定边界条件、特定材料模型、特定求解方法、人工调参；右侧标题为“A Physics Engine”，标注它的定位是证明大量不同物理问题可以被稳定求解，对应要点包括任意合理资产输入、复杂接触与约束、多物理场交互、数值稳定性、规模化计算吞吐量。](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1HiccYeo8ujw5JteYMN0S7xDyjcgU8reiagvkeFTZMIgKPzIOLwPdO9B7F8RPbNBNpUhMuqhvz5ZQWoBdDfoYw8icDNvcVIx3cLQ/640?from=appmsg)

**首先，需要为任务选择适宜的物理保真度：过度简化会丢失影响机器人操作的物理行为，保留全部细节又可能让计算成本难以接受。**

乔怿凌提到，物理模拟本身就是对真实世界的简化，研发中需要判断哪些细节可以省去，哪些物理关系必须保留。

这也涉及不同物理模型之间的耦合。例如夹爪抓取软物体，手指施力会改变物体形状，接触位置和受力也随之变化，反过来影响夹爪的运动。刚体求解器需要知道软物体给手指的反作用力，软体求解器则需要知道手指如何挤压它。章正宇解释，如果两边分别用不同的求解器，就需要一个 coupler（耦合模块）传递接触信息，让两边的计算相互配合。 **也可以把刚体和软体放进统一的求解问题中，在同一次求解里处理它们的交互。**

**有了物理模型，还需要将它组织成能够高效求解的数学问题。**

MuJoCo 将接触约束求解组织为凸优化问题，便于高效求解。但当一个场景中的物体和接触大量增加时，需要一起求解的变量与约束也会增多，计算成本随之上升。 **引擎仍需要针对这些复杂场景优化求解方法。**

NVIDIA 的章正宇用 Newton Solver（牛顿法）与 PGS 的取舍解释这一点：牛顿法利用海森矩阵提供的曲率信息计算更新方向和步幅，可以减少迭代次数，但每轮的矩阵计算较重；PGS 逐个修正约束，单轮成本低，却可能需要更多轮迭代。

![这张图展示了四类不同T（10、50、100、150）对应的函数景观，上方的3D曲面图下方配有等高线，下方的海森矩阵图随T增大，数值κ从1.1逐渐升至82558.3，其色彩从偏黄色的对角规整分布，过渡为带有渐变效果的对角分布，能体现仿真中数值计算随参数变化的特性，与文档里关于牛顿法和PGS在不同约束规模下的性能差异的内容相呼应，直观呈现了相关物理建模里的数值变化规律。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA2OMOccrsNbs1ObaLYcvRFicq6FyM3xAxptuQPbcm4NfVHl0v8JpgDdUTMtWNdY6c7GeDov7NHNb2f50KJeiahkAcj1ictWOOzdag/640?from=appmsg)

这会导致在机器人刚体少、接触关系少时，Newton 类方法的矩阵规模可控，收敛优势明显；一旦接触与约束大量涌现，矩阵构建和求解的代价就会凸显，而 PGS 类方法可能就更有性价比。

场景的复杂程度也会对计算方式提出要求。过去常见的机器人训练场景只有一个机械臂和几个物体。进入工厂等复杂环境后，随着参与交互的物体和接触关系增多，原有求解方法的计算成本可能明显上升。相互依赖的计算还会增加 GPU 的访存和等待开销。 **因此，仿真引擎需要根据场景调整求解方法，让计算更适合并行执行，才能有效利用增加的算力。**

![这张对比图展示了两类不同复杂度的物理仿真场景，对应文中提及的仿真引擎需根据场景调整求解方法的核心观点。左侧是标注为“简单物理系统”的仿真场景，蓝白机械臂正对白色立方体执行操作，下方说明其特征为少量物体、有限自由度、少量接触。右侧是标注为“复杂物理系统”的仿真场景，机械臂处于被大量散落绿色小球、多类物件填满的抽屉柜环境中，下方说明其特征为大量物体、复杂约束、密集接触，直观呈现出不同仿真场景的复杂度差异。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA3dNVDywwomL4yR6UT1pHGGBgricbx5N7cla9fSztENwFuictcekynOVOBS8tK0ArNezqUMwKFic5jFIrhwkic3ffl63ejBx7gRcgE/640?from=appmsg)

**这样的工作对人才要求也很高，需要将物理建模与底层计算实现衔接起来** 。而章正宇提到，仿真的入门门槛很高，过去“做 Simulation 的人是比较少的，懂 Simulation 的人也是比较少的”。能够承担这些工作的人才有限，也增加了将研究方法做成实用引擎的难度。

| ![这张分层示意图完整呈现了从物理建模到数值求解的全流程核心环节，左侧的竖箭头标注出“从物理建模到数值求解”的整体走向。图中将全流程拆解为5个依次递进的层级，每个层级都明确标注序号、对应主题，还配有代表性技术示例与对应的本质说明，依次为几何表示、材料模型、离散化、接触处理、数值求解五个步骤，清晰展现了传统物理仿真的核心技术链路，直观诠释了物理仿真全流程中各环节的核心定位。](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1qjAuZiarOHmVI2dnLJ1aMQdjSvDsnPEFozVQnt8AAejsZnUwE3QbW4OF9hNYsW6aUXicNTpsjkJDtdNNvBblDmwM2Uob94UZc4/640?from=appmsg) | ![这张图展示了物理仿真的四层技术架构，底层对应现实世界的物体，包括机器人、杯子、布料、液体、人体等。第一层是几何表示，说明物体长什么样，包含凸包、三角形网格、SDF、原始形状、凸分解、高度图等选项。第二层是物理建模与离散化，说明物体受力后如何运动、变形，涵盖刚体动力学的刚体、有限元法FEM、物质点法MPM、光滑粒子流体动力学SPH。第三层是碰撞与接触，说明物体在哪些位置接触、接触力如何计算，包含CCD连续碰撞检测、GJK/EPA、IPC接触势能、罚函数/约束Penalty/Constraint。第四层是数值求解，说明如何高效稳定求出下一刻的物理状态，包含牛顿法Newton Method、PCG、PGS、XPBD、隐式Implicit、显式Explicit，最终输出下一刻的物理世界，包括位置、速度、形变、应力、接触力。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA1NBZibxjiaD2OOSjOfWLwHs8ibczRWk0dj3BdmM26jV0Av3Xoj4fvU2Rwf7tKyEqqBvV8bicRehGMLYCl0UL9l3PNuh51GDffXZcs/640?from=appmsg) |
| --- | --- |

- **传统仿真的另一条路？**

但物理仿真行业面临的其实是一个更加普遍的问题： **当我们试图将仿真的覆盖范围从有限的物体和场景拓展至更加复杂的真实物理系统时，物理信息的获取、数学表达及数值计算，都可能成为制约其规模化的因素。**

这与 Bitter Lesson 所讨论的长期矛盾有关：依赖人类知识工程的方法，如何与能够持续利用更多计算的搜索和学习竞争。

另一条路径是让模型参与物理建模与计算，也就是 Learning-based Physics。行业里的大家选择让模型学习的东西并不一样：

![这张图展示了Learning-based Physics的潜在技术覆盖范围，包含与物理计算相关的完整流程及对应的技术分支。流程从真实物理现象开始，依次经过表达物理现象、辨识物理属性、计算物理变化，最终得到物理计算结果，各环节并非彼此独立。图中右侧的Learning-based Physics技术分支，对应了流程中不同环节的内容，其中对应辨识物理属性的System ID部分，明确标注了PhysTwin；对应计算物理变化的Learned Dynamics部分，标注了RoboCraft；此外还包含表征学习、Neural Solver两类技术。该图直观呈现了基于学习的物理学与物理计算各环节的对应关系。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA2KwyCic1SHuLLD88cGzdgibXaIP857ibFBkwy97INTyC571s6GrQibbrzEKb77JEWmkzCeFUtYfMicaSmQjWJfZGo1QW0XGuseehIg/640?from=appmsg)

李昀烛（Yunzhu Li）教授团队的 PhysTwin 根据真实交互辨识已有物理模型中的参数。RoboCraft 和 RoboCook 学习可形变物体受到操作后如何变化。

题外话，关于可形变物体的操作，2023 年 CoRL 上有一篇我非常喜欢的工作：RoboCook，让机械臂学会了包饺子。它需要理解擀面杖、模具、刀具等不同工具如何改变面团的物理状态。研究团队利用每种工具约 20 分钟的真实交互数据，学习面团的动力学模型，并基于这一模型进行规划与控制，最终实现了包饺子等复杂的柔性物体操作。

一个有趣的想象是，如果今天将 Astra 这样的基模接入 RoboCook，让大模型负责认知、推理与任务规划，而将具体的物理交互交给已经学会“面团动力学”（本人发明的名字）的模型，或许我们能看到一些与三年前 Demo 里截然不同的饺子。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA3tiaAxx9NicmxVndqzqqykp0VibuIzFjo6cHYGxvs6eMHfFYkT6QfcCNlJrWyTMqtOY4iclWebNasEkQxwIjr6MUialjW9oznFmDD4/640?from=appmsg)

RoboCook: Long-Horizon Elasto-Plastic Object Manipulation with Diverse Tools（CoRL 2023）

SuperMimic 从 MuJoCo Warp 的仿真数据中，学习机器人执行动作后的状态变化，再用学到的可微动力学模型训练控制策略。

物原科技的 TensorOrbit 学习的是场景对机器人动作的响应：给定初始场景和机械臂末端轨迹、夹爪开合，预测物体如何移动或变形。团队在访谈中强调，他们想提供一个可以持续交互的环境，让 agent 根据动作的后果反复尝试、调整策略。

清华大学博士生、UniLab 核心作者贾宇飞在访谈中提出过一个想法：“我觉得最好就是把全世界所有的这种写各种各样千奇百怪求解器的人都聚集到一起，然后给 AI 喂数据。”多年积累的求解经验，本身也可以成为学习对象。

虽然学习的对象不同，Learning-based Physics 仍被寄望于从更根本的层面解决问题。但 coding 正在推动传统仿真继续进步，相比之下，这条学习路线似乎反而变得更弱势。

**相比于方法是否由数据驱动，准确性更重要。Coding 又在推动传统仿真改进，因此 Learning-based Physics 需要在准确性、速度等维度全面超越传统仿真，才有胜出的可能。**

## 03仿真如何服务训练范式的变化：从评测到 RUA 和 post-training

传统仿真行业长期服务于动画、工业设计、工程分析和数字孪生等领域，而现在出现了一类新的潜在客户： **Robotics Foundation Model 的开发者与使用者，包括大模型公司、具身基模公司以及机器人部署公司** 。

很长一段时间里，由于仿真与真实世界之间的差距较大，仿真的一些优势被忽略了。

**真机世界无法像算力一样扩容，一个机器人同一时间只能运行一条策略，每次失败都伴随硬件占用、场景复位和人工判定。**

**仿真是一个比较好的 evaluation 场域，对 System 0（底层动作控制）和真实部署的关注，也让行业期待更好的 benchmark。训练范式的变化又给了仿真新的作用：它的 rollout 成本比真机低，能够通过代码调用，适合 agent 反复测试和修改策略。随着 Astra 等模型在操作任务上的零样本能力提升，LLM 又让环境搭建更容易自动化，在大规模并行环境中继续做 post-training 也有了更好的基础。**

- **Evaluation & Benchmark & Verification：我们需要更好的评测**

*“没有一个 Scalable 和 Reproducible 的 Eval 方法，对于 Robotics Foundation Model 的迭代来说，是很痛苦的。”*

即使头部具身模型厂商暂时不认为仿真数据能够有效帮助其模型训练，也不意味着它们不需要仿真。以 Physical Intelligence 为例，即使一家模型公司对使用仿真进行 Training 的兴趣有限，也对 Simulation-based Evaluation 有很强的需求。因为随着模型不断迭代，研究人员必须知道新一代模型相比上一代，究竟在哪些能力上取得了进步，又在哪些能力上出现了退化。

近期 LiberAI 与 Kimi 合作探索的 Auto Research Loop，提供了一个非常有意思的案例。

LiberAI 把线上仿真中的用户轨迹交给 Kimi 分析，依据失败原因调整数据与训练配置，再用统一评测检验效果。双方披露，一周迭代后，一项基于 Liber-0 的线上仿真任务成功率从 45% 提升至 95%。

![这张主题为“进步的复利”的示意图，展示累计有效研发进展随研发时间的变化规律。图中呈现两条增长曲线：代表常规研发的曲线增长平缓，标注“RSI驱动研发”的曲线增速逐步加快，代表未来探索的黑色虚线延伸至标注“机器人的硬件Coding时刻”的节点。图的右侧标注了 LiberAI 与Kimi合作的实测结果：单项线上仿真任务仅经过一周迭代，任务成功率从迭代前的45%大幅提升至迭代后的95%，直观印证了仿真驱动的研发模式可快速实现能力跃升的效果。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA1UgporXX455B9sibFicTYIb3ylw6Obv6stCtoxfCAE9GEeUPheoMJlbrwD8Oxy5aWskkZhbPGEAVu3Cr0Gd1ZIDAXAegibORt6Zc/640?from=appmsg)

这一案例的意义并不只在于成功率的提升，而在于我们已经看到 Evaluation 可以开始参与定义下一轮研究：需要补充什么样的数据和环境？乃至迭代仿真器？

Kimi K3.1 Pro 的技术报告还展示了一个人体运动控制的仿真实验：当继续调整 Reward 无法有效改善手臂运动时，Kimi 转而检查仿真器本身的动力学计算，通过开环实验识别并修正了肩部肌肉力臂计算中的 36 处错误，随后重新训练 Controller。

![这张图呈现了人体运动仿真的实验效果演示，画面中的仿真模型以白色头骨搭配彩色分区展示的肌肉与肢体结构，呈现出标准的迈步行走姿态。图的左上角标注文字为“5: DEP-MPO + repaired dynamics”，对应修正动力学后的仿真实验状态，直观体现了修正肩部肌肉力臂计算的36处错误后，优化后的人体动力学仿真效果，呼应了Kimi团队调整奖励函数仍无法改善手臂运动时，转而修正仿真器动力学计算以支撑后续控制器重训练的相关内容。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA2icQ00xFr8g390GtXCN8FAQWtuAEQtz08ib1EkWqOJ5VDlTWm2HTmI1x2Pib0r2LATNHLSOOBZw7Ke95tpGewghCdH8K4mo4We84/640?from=appmsg)

**过去，仿真器的改进与模型的改进往往是两个相对独立的研发过程。但如果 AI 能够参与失败归因、实验设计及物理系统的优化，那么模型的评测结果就有机会反向驱动仿真器的改进，而改进后的仿真器又能够进一步支持模型研发。**

**这里有两个值得关注的问题：**

一个是过去不少仿真 benchmark 主要是桌面操作，且重点仍在 planning，哪怕是移动操作也是简单任务的拼接。在章正宇看来，越偏规划的 benchmark，越容易被大模型解决。我们需要 **更多考验运动控制和 dexterity（灵巧操作）的任务，例如只有几秒钟、却要求精细接触控制的插接** 。 **这也要求仿真环境能准确表达动作引起的物体变化和复杂接触。**

**第二点是面向真实任务的 benchmark** 。

Genesis 的乔怿凌和我们分享，团队在部署中才发现，工业缠线、物流打包中常见的胶带，仿真支持却很有限。要模拟胶带，团队需要重新推导黏性的数学表达；胶带一层层缠上去后，如果每层都继续计算形变和碰撞，速度又会明显变慢。于是，他们把已经黏合在一起的部分近似为刚体，省去这部分不必要的形变计算和碰撞检测。

**除了评测之外，一个合理的 Verifier 也很重要。** 我们来看一个用纸擦干桌面水渍的例子。如果希望完整模拟这一物理现象，就需要同时表达桌面的刚体动力学、纸张的形变、水的流体运动，以及吸水和毛细现象等复杂物理过程。但如果我们只是希望判断机器人是否完成了擦拭桌面的任务，那么通过视觉信息判断桌面上是否仍然存在水渍，可能就已经足够。

![这张图以左右分栏的对比形式，直观呈现不同学习目标对应不同粒度的信息需求。左侧“Physics Modeling（物理建模）”板块，配有箭头指向的带网格形变拭擦介质、带蓝点水渍的平面的示意图，标注有“形变·接触·摩擦·流体”，对应问题“物理过程如何发生？”，匹配学习机器人擦拭动作所需的复杂精细物理信息。右侧“Visual Verification（视觉验证）”板块，用带水渍的“Before”栏到带绿色对勾的“After·Success”栏的箭头示意判定流程，对应问题“结果是否符合目标？”，匹配判断桌面是否擦干的简化视觉核验信息。图底标注点明核心：不同的学习目标需要不同粒度的信息。](https://mmbiz.qpic.cn/mmbiz_png/fWaHMZicFlA0n2UltUx4XsmGaicbpvJIXPGBlq2CPM99f8u1ey3LAJ7PbdvtV8SKHzSw00OO5nXO73bV3ZLXeMad2diaAscHrbrTUd9bI1ibAZI/640?from=appmsg)

部分任务可以用状态机或生成式视觉简化环境；要让机器人学会擦拭，仍需表达施力和运动怎样改变纸张与水渍。判定桌面是否擦干所需的信息，可以比学习擦拭动作所需的信息简单。

随着模型所处的控制层级及学习目标发生变化，我们对于物理仿真精度和反馈信号的要求也会发生变化。

对于底层运动控制，我们可能需要通过精细的物理状态、接触信息及连续的 Reward 来优化 Policy；而对于上层任务规划和语义理解，则可能更多依赖对于任务结果的判断。

这也是我们认为 Visual Verifier 值得关注的原因。机器人领域的判别机制不一定全部来自物理仿真器， **它既可以依赖仿真器内部的 State 和数学规则，也可以通过视觉模型对操作过程及任务结果进行语义层面的判断。**

尤其是在机器人走向真实环境之后，我们无法像在仿真器中一样直接读取完整的物理状态，此时，具备可靠视觉和语义判别能力的 Verifier，可能成为连接仿真训练与真实部署的重要环节。

- **Agent 友好的仿真器比任何时候都重要**

Genesis 的乔怿凌也谈到，仿真器需要有“清楚易扩展的架构”。agent 看懂引擎的组织方式后，就能在已有物理计算能力的基础上，为具体任务增加功能。

**例如，基于 Genesis、面向 coding agent 设计的机器人学习框架 Eden，把** 一项任务的场景和训练配置放在同一份配置里。agent 想调整奖励时，可以通过命令行检索现成组件，修改配置后运行任务；写错参数，报错也会指向需要修正的地方，让它能够继续调试。

Steel 则把场景调试写成了 coding agent 可以执行的工作流程。例如，遇到物体抖动或穿透，流程会给出排查命令和验证标准；修改求解器之后，还可以在同一组场景上比较前后结果，检查有没有引入新的问题。

- **用仿真构建并行环境、服务后训练，正在成为趋势**

LLM 的发展已经展示了一条路径：在预训练之后，模型继续在 sandbox 中通过 RL 提升能力。随着 VLM 的理解能力和动作模型的执行能力提升，仿真因此有机会成为通用机器人模型做大规模 RL 后训练的 sandbox。

多个本体、不同任务一起运行时，每个环境的自由度与接触数量可能相差很大。一个环境只有机械臂和少量物体，另一个可能有高自由度的手和密集接触。 **如果整个批次按最复杂的环境分配空间和计算，其余环境就会产生大量无效工作。任务多样性提高之后，仿真器需要更细致地组织这些不同的计算负载。**

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1cF6vZ7cQIAw2MjSTcLTgGPFxpDRQ8sHL1AanEOGIMTibtQmiavla81ykrIHXrLzX0Z4gYjbsoibt784CQ4Gh4R5BYsaetYur3mA/640?from=appmsg)

Massively Parallel Environments  
Isaac Gym：多个结构相似且相互独立的物理环境。

Skild 与 NVIDIA 合作的 Steel 是 Newton 中面向这类问题的刚体求解器。它按环境组织求解，并根据关节规模分组，减少异构任务批次中的填充和计算浪费。

- **仿真也在尝试提供优化方向** **：可微仿真器**

如果一个 Verifier 能够告诉机器人，它刚才的操作是成功还是失败，那么它能否进一步提供更丰富的信息，告诉机器人应该如何调整自己的行为？

**这就引出了近年来在机器人研究中频繁被提及的一个概念：Differentiable Simulation（可微仿真）。传统仿真只需要实现前向的物理计算，而可微仿真还需要提供与之对应的逆向计算。**

我们可以将梯度非常简单地理解为一个高维空间中的斜率。

假设机器人正在尝试推动一个物体。传统仿真器可以告诉我们，当机器人施加某个方向和大小的力之后，物体最终移动到了什么位置。如果这个位置不符合我们的预期，我们可以重新尝试不同的动作，通过不断探索寻找更好的操作方式。

但如果仿真器能够进一步告诉我们，当施力大小、方向或接触位置发生微小变化时，物体的运动结果将如何变化，那么我们就获得了物理系统对于输入变化的敏感性信息。这就是可微仿真能够提供的梯度信息。

这也成为了多家仿真器团队共同探索的迭代方向：Genesis 提供部分刚体、MPM 和显式 FEM 等可微路径；MuJoCo 的 MJX-JAX 支持自动微分；Newton 也为部分求解器提供可微工作流。各自支持的接触和耦合范围不同。SuperMimic 选择学习一个可微代理模型。它用 MuJoCo Warp 产生的状态转移训练动力学模型，再在短程预测轨迹上反传梯度，更新人形机器人的动作跟踪策略。

- **仿真基础设施的重要性上升，优化范围扩展至整条训练 pipeline**

并行仿真只是训练效率优化的一部分，物理状态更新之后，还需要把场景渲染成图像供视觉模型使用，渲染的速度也会影响训练效率。

贾宇飞参与的 GS-Playground（RSS 2026）是这一方向非常有代表性的工作。通过将并行物理引擎与批量 3D Gaussian Splatting 渲染相结合，该系统在一张 RTX 4090 上实现了 2,048 个并行场景下、约 10,000 FPS 的 640×480 图像总渲染吞吐量。 **它尝试将物理状态与视觉状态组织在同一个高吞吐量的计算系统中，使视觉模型能够以更低的成本获得大量交互观测。**

章正宇还提到，仿真其实很多时候并不是瓶颈，VLA 的推理和更新可能占主要开销；换成复杂柔性操作，物理计算又可能成为瓶颈。优化需要依据当前配置的实际耗时。

![这是一张名为“Collector·交互经验采集”的机器人Online RL简化计算链路流程图。图中上方虚线框内分为两大模块：左侧是Policy Inference模型推理，输出Action至右侧的RL Environment；RL Environment自上而下分为三个层级，依次是Physics Simulation计算状态转移、Sensor & Rendering生成视觉及传感器观测、Reward & Reset任务判别与环境复位，该模块回传Observation + Reward至模型推理模块。下方的Learner·Policy Update模块接收链路产出的Trajectories数据，计算训练目标并更新模型参数，最终输出的Updated Policy可生成新的交互经验。图注说明Collector负责产生交互经验，Learner负责利用经验更新模型。](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1jeuJY2puPzM7K1z4HXsCbA995HDx8tTVOQspNdJ23A2j0EiaPhLpHocsKPzA6HTaj9mCZyDoNVyagNQWjiaR0YwVAa4A4MjLIE/640?from=appmsg)

RLinf 在 BEHAVIOR 中按模型需要生成图像：VLA 一次输出一组动作时，中间步骤继续推进物理，只在模型需要新观测时渲染。团队也移除了无用视窗和观测，并让环境计算与模型推理交叠运行。

在四张 RTX 4090 D、OpenPI Comet 3B 的特定配置中，端到端 rollout 平均单步耗时由 1028.7 毫秒降至 41.2 毫秒，约快 25 倍。这测量的是交互采集速度。

![](https://mmbiz.qpic.cn/sz_mmbiz_png/fWaHMZicFlA1XRqBtHHAEcU6VURfJ9cZsLjPLKhaez1zrElo8QdmpF4Rniaeicicib7jgic87A4dSHoc18agKdOMLdlF5CbIHccibiahmvDjlXaPkc8/640?from=appmsg)

RLinf 官方技术报告：Accelerating the “ImageNet Moment” of Embodied AI

Isaac Lab 3.0 的统一任务接口和多后端支持，则让训练任务可以按需要组合物理与渲染组件。

在与 Genesis 团队的交流中，他们也描述了类似的优化过程：从底层 Compiler、Physics Solver 的矩阵计算，到数据存储、Device 之间不必要的数据复制，以及 Simulation Engine 与 Training Infra 的结合，每一个环节都需要进行细粒度的 Profiling。

**这些工作共同指向了一个趋势：随着 Robotics Foundation Model 的发展，仿真基础设施正在逐渐与 AI Training Infrastructure 融合。**

## 04训练范式和仿真环境的生产方式变了，仿真的什么环节变得更重要？

前面讲到了仿真自动化的进展和瓶颈，以及仿真在训练中地位的变化。我觉得，我们可以据此做一些可能有些武断的推演。

- **趋势一：对仿真工具提供方而言，单纯制作资产可能不再具有竞争力。更重要的是改进物理引擎以支持 Real2Sim，增强可微仿真与 GPU 并行能力，并让仿真环境更便于 agent 使用。**
- **趋势二：规模化供应训练环境，有机会形成独立业务**

LLM 的 post-training 已经催生了提供训练环境和 sandbox 的公司。例如，Mechanize 为 coding agent 构建软件工程任务，由评分器评价完成情况，把结果用于 RL 和评测。

如果说过去仿真行业的主要产出是 Asset、Scene 和 Synthetic Data，那么随着机器人模型开始更多地依赖交互式后训练，一种新的产品形态正在出现：RL Environment。例如，光轮推出 RoboFinals RL Environments，其实就是想要迎合这样的需求。

这也意味着，仿真公司的产品不再一定是一批预先生成好的数据，而可以是一套允许模型不断产生新数据、新经验和新反馈的环境。

在与 Genesis 团队的交流中，他们也提到了类似的变化。过去机器人行业更多关注用于 Imitation Learning 和 SFT 的数据，但随着 post-training 的重要性提升，环境正在成为模型迭代中越来越重要的资源。

不过，Environment 的价值并不只取决于它的生产数量。

**Genesis 特别强调，对于 RL 而言，环境本身需要具有足够的 Diversity，同时需要理解哪些任务真正具有业务价值，以及为了支持这些任务，仿真器需要具备哪些物理 Feature。**

在这个需求下，和模型厂商紧密结合，了解模型迭代的需求并且快速交付高质量的环境，是必胜的法宝。同时，这些环境可以面向部署进行打造，帮助模型厂商减少在真实世界的试错成本，类似的公司是 Moonlake。

- **趋势三：** **无论是 Agent 迭代 policy，还是 post-training、evaluation，仿真都会更深地融入模型公司的整个 pipeline**

Genesis 的乔怿凌谈到，他们会在真实灵巧手上做标定，用测到的参数调整仿真模型，让仿真中的手具有与真机接近的动力学。模型在环境里训练时，也要处理实际控制链路中的延迟。团队自己还在设计本体，因此，硬件设计也在调整范围内。模型在仿真里接收的图像，也要尽量接近真实相机的观测。为了同时满足训练速度的要求，团队还自己编写了渲染引擎，并针对 GPU 进行优化。

**同时，** **真实任务会影响仿真器该做什么，以及做到多保真。**

亮源团队和我们交流时谈到：“如果一个公司只做数据的话，是很难知道到底这个下游的训练要什么东西。”因此，“数据合成管线和你的评测管线一定要是打通的”，用真机和仿真评测判断：应当提高物理精度、渲染质量，还是把算力用于扩大场景覆盖。

**全栈公司可以根据模型的训练结果，反过来调整数据生成的 pipeline，也更清楚自己的 evaluator 该怎么迭代。部署** **的任务也会进入评测** **。自建仿真可以建立在通用引擎上，围绕自己的任务持续做联合优化。**

我推断，模型公司会越来越重视自己的仿真 pipeline。Skild AI 已经在为大规模、多样化的训练开发 Steel，LiberAI 也让用户在仿真中上传新物体，测试模型的操作能力。我也相信，OpenAI、Anthropic 这些大语言模型公司如果继续深入 robotics，会搭建自己的仿真 pipeline。真实世界则是仿真的 reference，也为环境和任务的设计提供先验。

## 05写在最后

如果再回过头来思考这段时间的变化，本质上是大模型让传统仿真脱离了苦涩的教训，获得了可以自动化和可规模化的能力。

而在虚拟世界的迭代，恰是LLM最擅长的，也是保留下来的验证过的范式。这背后也是从纯粹的BC转向agentic robotics 以及 vlm post train 训练范式的转变。

仿真也要正从刻画世界，转向构建模型能够在其中行动和学习的环境，成为模型能够持续行动、获得反馈并不断进化的训练场。

感谢 NVIDIA 的章正宇、Genesis AI 的乔怿凌、清华大学的贾宇飞，以及光轮、物原科技和亮源团队在交流中分享的研究与工程经验。许多在论文和产品介绍中一笔带过的细节，正是在这些讨论中逐渐清晰，也让我们对仿真正在发生的变化有了更具体的理解。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过
