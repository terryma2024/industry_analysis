---
source_id: "SRC-robotics-803"
title: "2026机器人顶会Best Paper盘点：机器人通用能力背后的五条技术路径"
source_type: "wechat_article"
publisher: "Lumina具身智能 / Yuting"
source_date: "2026-11-23"
url: "https://mp.weixin.qq.com/s/tUaMXFoKzvQ8HSbGcijKxA"
evidence_grade: "C"
capture_method: "defuddle"
captured_at: "2026-12-01T07:06:54+00:00"
tags:
  - raw/source
  - source-type/wechat-article
  - evidence/c
aliases:
  - SRC-robotics-803
---
# 2026机器人顶会Best Paper盘点：机器人通用能力背后的五条技术路径

Yuting Yuting Lumina具身智能

在小说阅读器读本章

去阅读

****开篇｜机器人应用的现场瓶颈****

在最近的几次展会上，都能看到具身展位非常热门，WRC更是成为了遛娃圣地。不过我发现很多机器人任务展示，在现场仍然会有好多次失败。所以就算是模拟成几乎跟实验室同样的场景，成功率也会大大下降，而放进真实环境里持续工作更是难上加难，我们的大具身时代什么时候才能到来，历娜！

回看今年四大机器人顶会的获奖研究，大家的关注已经从动作本身延伸到训练成本、数据迁移、物理交互、长程记忆和现场恢复。

看完best paper，我就有个疑问，这些能力究竟能不能在真实场景里连续工作？

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2QMvTWX5LgGnF3qzw8Rgo1o8ZniaFx5wduGpniadeCKn94iazZbsS3Ez9dgT1ePdm8KWxCuqehkhnUqczz7mPD4tH3ibDZQvkHoRqU/640?wx_fmt=png)

我将12个获奖论文总结成了5种技术方向，今天就来聊一聊这些文章的应用价值，看看这些研究对应的技术是什么。

| 技术  方向 | 应用难点 | 相关获奖  论文 | 应用价值 |
| --- | --- | --- | --- |
| 1 训练效率 | 高维强化学习、世界模型和扩散策略消耗大量算力与时间 | FlashSAC · SuperMimic   Muninn | 缩短训练与推理等待 |
| 2 动作数据 | 人类动作无法直接适配机器人身体和接触关系 | OmniRetarget | 降低示范重采集成本 |
| 3 物理交互 | 视觉和语言缺少执行器、力觉、几何与全身控制信息 | NeuralActuator · SteadyTray · Camera Conditioning | 提高接触可靠性和移动操作稳定性 |
| 4 长程任务 | 单步成功无法保证多阶段任务连续完成 | SymSkill · LT-Mem · RoboTTT | 组织技能、保存状态、支持恢复 |
| 5 真实任务 | 抓取和导航要在环境变化中保持连续完成和故障恢复 | Picking Bins Empty · VL-Nav | 转化为持续感知、操作和导航能力 |

****训练效率：用更少算力学会更多动作****

机器人训练贵，原因往往来自探索、仿真和推理同时消耗时间。

高维动作空间让探索变慢，接触动力学让样本难以复用，扩散策略还要重复运行去噪网络。团队每多试一轮策略，都要重新承担GPU时间和真机验证成本。

接下来的工作分别从三个环节入手，看看它们如何减少训练和推理的时间。

**FlashSAC：大吞吐、少更新的**

**高维强化学习**

RSS 2026 · Outstanding Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/VXT2numxe2RQlcQVkNTia8xn3EkNdJAMviau6y5AEw3pbL94EPVOHkvqcFCsibxBqy2rsWMggnWKSAZ7VIcrxu9gT7CibJaMCyTZ1HMibemj6u8k/640?wx_fmt=jpeg)

FlashSAC：多组仿真任务、训练曲线和 Unitree G1 仿真到真机结果

FlashSAC主要改的是SAC的训练组织方式，保留了离策略框架。

它把采样、回放和网络更新重新排布，用更多并行环境持续收集轨迹，扩大经验池，让模型每轮更新都能接触到更丰富的数据；同时降低更新频率，减少对同一批经验的重复计算。网络侧则扩大Actor和Critic容量，并对权重、特征和梯度加约束，压低Critic在高维控制中的估计漂移。它仍然沿用SAC，只把数据吞吐、模型容量和训练稳定性放在一起调整。

具体配置上，FlashSAC使用1024个并行环境，回放池最多容纳1000万条转移，Actor和Critic采用约250万参数、6层网络，再配合大批次训练。这样可以在保留离策略学习优势的同时，把更多算力用在有效样本上。

对研发团队来说，训练时间缩短后，同一算力预算可以支持更多奖励函数、传感器配置和恢复策略的尝试，也能更早把真机验证、异常场景和安全边界放进迭代。

**SuperMimic：用共享可微世界模型训练全身动作**

CoRL 2026 · Best Paper Award

![](https://mmbiz.qpic.cn/mmbiz_png/VXT2numxe2SP5eOCy7QmyOUr2H5yk8aXBVAYgqQk4iaLxSPCUaPJuicDp7rby8icicdrryHYVU4OcibyAUCVzMPvAgWDVOxNduBib4L4vJkuWaCYs/640?wx_fmt=png)

SuperMimic：共享可微世界模型、全身动作学习与 GPU 训练规模对比。

SuperMimic先用刚体模拟器记录转移，再学习一个共享机器人动力学的可微世界模型。策略在短时想象轨迹上更新，梯度通过世界模型传播，训练时不必对原始模拟器里的不光滑接触求导。

在129,514段动作的覆盖测试中，SuperMimic用一张H100训练3小时就超过SONIC发布模型的归一化回报，SONIC的对照训练使用128张L40运行7天。2张GPU训练9.8小时后，SuperMimic在这组训练动作上没有失败，SONIC发布模型有179段失败动作。策略还转移到真实Unitree G1，完成跳跃、侧滚和翻转等动作。

SuperMimic更像人形机器人研发基础设施的一次改造：动作库扩展少依赖计算集群，多依赖世界模型覆盖、误差监控和真实执行接口。

**Muninn：用缓存复用减少扩散策略重复推理**

RSS 2026 · Outstanding Student Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2TiaKxkqgTPzeqNiaibKlbzT3P9O5zpEZvGfz4H8Ss4RNfAz8eh8JMVMH6bMxPWFaDDsgK2G3ic19XNYBqPmicC3UgM9ZfIISMjI03Q/640?wx_fmt=png)

Muninn：扩散策略缓存复用与规划、操作实验

扩散轨迹规划器每一步都要运行去噪网络，Muninn保留原有模型和网络结构，利用采样器系数估计复用缓存输出可能带来的轨迹偏差，再把允许的偏差设为预算。偏差预计较小时复用上一步结果，超过预算时重新计算。

论文报告了最高4.6倍的墙钟加速，测试覆盖D4RL离线强化学习规划、构型空间运动规划和视觉运动扩散策略，任务和安全指标保持不变。作者还在导航和操作硬件上做了闭环部署。它优化的是推理阶段，因而可以直接叠加到已经训练好的轨迹扩散模型上。

Muninn可以先作为运行时包装层接入已有扩散策略，让相同硬件留出更多感知和纠错时间。

****动作数据：把人的动作变成机器人的轨迹****

人类动作视频或动作捕捉数据不能直接驱动机器人。人的骨骼比例、关节范围和足底接触方式与机器人不同，手在桌面、箱体和地面之间建立的接触关系也无法靠逐关节对齐保留下来。若参考轨迹出现脚底滑动、身体穿透物体或手与物体脱离，后续强化学习会被迫用奖励函数补救。

接下来我们就来看看动作数据方面的工作。

**OmniRetarget：保留接触关系的人体动作重定向**

ICRA 2026 · Best Conference Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2ROKHzpmQsAxgQQvJGmef9FoM9h5lA9GmYUOnXZ9Ks5tPL57ONy8pCdNtibDAnWBuG3xW2s44LU9TPgsuXJDFNv7odkoib2K3icls/640?wx_fmt=png)

OmniRetarget：人体动作、交互关系和机器人轨迹生成

OmniRetarget构造包含身体、物体和环境采样点的交互网格，用拉普拉斯形变保持局部关系，同时加入关节范围、碰撞和足部接触等硬约束。系统还能改变物体初始位置、尺寸、地形高度和机器人身体，通过一次示范生成多个训练轨迹。

项目从OMOMO、LAFAN1和自有动作捕捉数据生成超过9小时轨迹。训练后的本体感觉策略在Unitree G1上完成最长30秒的跑酷和人机协同搬运，所有任务共用5个奖励项和4个机器人随机化项，没有使用课程学习。代码、重定向数据集和训练策略均提供公开入口。

对遥操作和人形机器人数据制作来说，这项工作解决的是示范轨迹难以复用。人工示范负责提供动作意图，重定向器修复身体差异和接触关系，强化学习再把参考轨迹变成反馈控制。产品团队可以因此减少每个机器人、每个物体、每块地形都重新采集示范的工作量。

****物理交互：让视觉、语言和物理信息进入控制回路****

机器人做装配、搬运和移动操作时，视觉给出外观和几何，语言给出任务意图，结果还会被摩擦、回差、接触力、相机安装位置和脚步冲击改变。

只靠视觉和语言，控制回路里仍然缺几类物理信息，所以物理交互至关重要。

**NeuralActuator：用执行器遥测补足低成本机器人的力觉**

RSS 2026 · Outstanding Systems Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2SF17vicO2wdZkniciaQGP4uMAwYjoCQhL8SrCXhFl6hoAcEgfVanMz1niaD4UUxobJg8nMJiaJMpnuK6lOKzp4Id0UwXLPQUd9lwYc/640?wx_fmt=png)

NeuralActuator：执行器动力学、外力估计和多机器人平台实验

低成本舵机中，电流到关节力矩的线性近似会受到摩擦、迟滞、回差和温升影响。

NeuralActuator做的事情，是把低成本舵机里难以直接测量的执行器动态，变成一个可以训练、可以放进仿真的神经模型。作者搭建双臂遥操作系统，把关节状态、目标位置、跟踪误差、电流、电压、温度等执行器遥测与外力标签同步记录，形成Neural Actuation Dataset。模型读取连续9帧历史信息，使用Transformer同时输出用于轨迹传播的力矩替代量、外力估计、接触概率和电机状态，再把这些结果接入可微仿真和行为克隆策略。

这项工作减少了对昂贵力矩传感器的依赖，并让同一个执行器模型服务于仿真、接触感知和控制。这里的力矩替代量用于轨迹传播，不能直接当作经过标定的物理力矩，Franka部分属于离线外力估计。

放到机器人系统里，它可以先作为现有控制系统的一层执行器感知模块。对于没有关节力矩传感器的协作臂和低成本机械臂，它可以估计接触外力、判断接触是否发生，并在负载变化时辅助修正轨迹，适合接触丰富的抓取、推拉、插接和负载保持等动作。电机状态分数也可以接入机械受限检测流程，帮助系统识别关节受到异常阻碍时是否需要降速或暂停。

**SteadyTray：用残差控制保持行走中的托盘稳定**

IROS 2026 · Best Mobile Manipulation Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2SQB8AzQTd9mnTjYQBkC2OVHiaqicaCZrN5taVgjLRKlqxav7dvdcicxNpUByibDORd25H1mOzEISzjpFocaQGbHGxibRIyfmql0wss/640?wx_fmt=png)

SteadyTray：行走扰动、托盘稳定控制和真实机器人携物实验

机器人端着没有固定的物体行走时，脚步冲击会先让躯干摆动，再通过手臂传给托盘，最后造成液体晃动或物体倒下。SteadyTray提出ReST-RL，保留一个已经训练好的行走策略，再训练一个残差模块专门抵消负载引起的末端扰动。

仿真中，ReST-RL在变速度跟踪任务上达到96.9%成功率，在外力扰动下达到74.5%稳健率。真实Unitree G1在被踢、物体被推以及携带咖啡杯、酒杯、医疗器械和食品容器时保持托盘稳定，物体更换无需重新训练。

SteadyTray的分工是底层步态负责走路，上层残差模块处理负载扰动。它适合服务机器人、医院运输和狭窄空间移动操作，但当前对象编码只支持单个物体，头部相机视野也较窄。

**Do You Know Where Your Camera Is?：用相机几何提升策略迁移**

ICRA 2026 · Best Paper Award on Robot Learning

![](https://mmbiz.qpic.cn/sz_mmbiz_jpg/VXT2numxe2S00scsPUpoE6DdaxzgtxBicVK0SRTlicRN0foMBxcI3t8vb3L5sGiaFOD6F0qEickNMzNGsZDVxDichfwWLLxz4LlOAFCdvAbXZIyI/640?wx_fmt=jpeg)

Do You Know Where Your Camera Is?：相机射线几何进入策略网络的结构和动作输出

相机在机器人系统里也参与定义策略看到的空间关系。行为克隆策略学到的是图像和动作之间的对应关系，同一个目标换到另一个相机视角后，像素位置、物体尺度和背景线索都会变化，策略容易把背景里的位置特征当成目标的空间关系。

Do You Know Where Your Camera Is把相机内参和外参转换成每个像素对应的6D Plücker射线，再与图像特征一起送进策略网络。使用预训练视觉编码器时，射线图先经过一个小型CNN，再和图像latent融合。没有预训练编码器时，射线图可以直接与图像拼接。策略拿到的信息因此包含目标外观、像素对应的空间方向和相机几何。

这项工作在ACT、Diffusion Policy和SmolVLA上进行了验证，覆盖6个仿真任务以及固定、随机化两种相机设置。结果显示，背景线索被随机化后，显式相机条件带来的帮助更明显，图像和射线图同步裁剪也会提升策略表现。

落地应用时，它可以为外置相机重新安装、机械臂更换位置和多视角部署提供统一的几何输入，减少策略对固定背景的依赖，适合抓取、插装和视觉伺服。

****长程任务：把多个技能连成完整任务机器人能否理解任务****

一项完整任务往往由多个动作串起来。比如机器人要先打开抽屉，再取出蓝色方块，最后把它放回指定位置，中间任何一步失败，后面的动作都要重新规划。

产品评估因此要同时看整项任务成功率、连续运行时间和人工介入次数。

**SymSkill：从未分段示范中学习可组合技能**

ICRA 2026 · Best Conference Paper Award

![](https://mmbiz.qpic.cn/mmbiz_png/VXT2numxe2QrDOUqqN0tSWAmEVNibLnRl9qlugUOvC3ZNcamfLIsSjTLN2w9DNKpiaBycJK7J9NhbAkG6MTfv7xhgHrr2dkPVuic7fFg1qmT28/640?wx_fmt=png)

SymSkill：符号谓词、技能组合和多步任务操作

SymSkill的核心，是把一段没有切分、没有标签的操作示范，同时变成三类可调用的模块。

系统先从示范中识别动作片段和物体之间的相对关系，学习“门是否打开、物体是否在容器中”这类谓词，再把谓词变化整理成操作符，并训练对应的SE(3)运动技能。执行时，用户给出目标状态，符号规划器负责安排技能顺序，运动策略完成单步动作，监控器发现偏差后还能在运动层和符号层分别恢复。

在RoboCasa的12项单步任务中，SymSkill达到85%成功率，并用同一批数据组合出一项包含6个技能的新任务。真实Franka机器人只用5分钟操作示范学习，就能根据目标描述执行12步任务。它的亮点是把技能学习、任务组合和失败恢复放进同一条执行链，换物体或换任务时可以沿用已经学会的谓词、操作符和运动技能。

在实际应用中，技能库可以承接开门、取件、放置、推合等重复动作，任务变化时由规划器重新组合。落地时需要处理物体状态误判、技能接口不匹配和恢复触发条件，感知、规划与控制也要维护一致的状态记录，便于系统决定何时继续、重试或停机。

**LT-Mem：用三层记忆保存长期场景变化**

IROS 2026 · Best Paper Award

![](https://mmbiz.qpic.cn/mmbiz_jpg/VXT2numxe2Q9yic6VoEO4WpdyU3NBZiaic3WwQAa7ndhBv4cy4zuzyY49d4S1OZd6cu8oyD1uek9icDIvDHJvic6ZQuGZ6kgnwfnPUDkWcPxLZag/640?wx_fmt=jpeg)

LT-Mem：多会话感知、长期记忆与对象检索流程。

LT-Mem面向长期场景理解，把对象记忆分成Live、Delta和Meta三层，分别保存当前状态、变化事件和长期波动统计。

它先通过多会话感知、三维实例对齐和持续身份关联，把不同时间看到的同一物体连接起来，再根据物体的变化频率判断记忆应该覆盖、保留，还是同时保存多个假设。最后形成Tri-Memory结构。Live只保存当前确认状态，比如物体现在位于哪里；Delta记录出现、移动、消失等变化事件，并保留发生时间和空间关系；Meta累积物体的稳定性、移动频率等长期统计。

这样，机器人回答“现在在哪里”时可以查Live，追溯“之前发生过什么”时可以查Delta，判断“这个物体是否经常移动”时可以查Meta，三类信息还能共同服务导航、问答和任务规划。

**RoboTTT：用测试时训练延长机器人策略上下文**

CoRL 2026 · Best Student Paper Award

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2SpXcQaARKkoLaj98k2rZ76qDToIIDMtd12HNIpgQLA30NorNPgwe66Boe4cC9Z6OOK1Jfmc5iaIBZicQC8uyuEqiczdhUnH90hU0/640?wx_fmt=png)

RoboTTT：长上下文策略、测试时训练和真实机器人任务

RoboTTT则把长历史压缩到快速更新的参数中。它将视觉语言动作策略的上下文扩展到8K时间步，论文报告真实机器人任务总体表现较单步上下文基线提升87%，并完成一项五分钟、十阶段装配任务。测试时训练让策略能够根据当前任务快速更新，同时也带来参数漂移、错误记忆和在线更新安全性等新要求。

LT-Mem和RoboTTT这两种做法都说明长程能力需要状态管理。对于持续运行的机器人系统，记忆模块要同时保存语言摘要、物体版本、场景变化、失败原因和恢复结果，才能支持故障追溯。

****真实任务：从一次抓取走向连续完成机器人能否理解任务并完成****

真实场景看的是一整条任务链。一次抓取成功只能说明单步动作完成，连续完成还要看物体变化、环境变化和失败恢复等任务的成功率。

**Picking Bins Empty：用层级回退策略提高复杂抓取完成率**

IROS 2026 · Best Paper Award（Industrial Robotics Research for Applications）

![](https://mmbiz.qpic.cn/sz_mmbiz_png/VXT2numxe2RUyAl1diawlg9TdltTmBNVs7TX68OrVic8tKwxTkLbuVickT0qN7DtfO2iaQUnibaGNibhXNfL7dI9zm4yHUKegbh9DCdYWiblLkWzBM/640?wx_fmt=png)

Picking Bins Empty：层级抓取选择、回退策略与在线反馈流程

传统模型法抓取依赖CAD、6D位姿和人工定义的抓取点，重复性好，但面对遮挡、姿态变化和候选点失效时容易找不到无碰撞抓取。模型自由法能够生成新的候选，但抓取成功率会下降。

Picking Bins Empty用四层层级系统连接二者。模型法作为主路径，模型自由抓取和探索代理作为回退，夹爪行程反馈再用Wilson区间给候选排序。

论文在三类物体的容器抓取实验中，模型法基线的平均容器清空率为50.9%，模型自由基线为100%，但模型自由的平均抓取成功率只有45.6%，模型法为99.1%。混合系统在30个容器中保持100%清空率，手工初始化条件下三类物体的平均抓取成功率分别为91.9%、83.6%和89.3%。

这组结果说明，单次抓取成功率和连续完成率需要同时纳入考量。更多候选和更多试探有机会提高成功率，也会增加试探成本与失败次数。实际使用时还要把连续抓取次数、单次尝试耗时、夹爪磨损和多件纠缠检测一起纳入评估。

IROS 2026 · Best Paper Award on Cognitive Robotics

![](https://mmbiz.qpic.cn/mmbiz_jpg/VXT2numxe2SzDIAHvUEbkP5mYmz910KOoFeicZNG53suS4oe2rueA69UnPf6bib5mnmKnyFwXGu2GzALWH6EMfbaPhJfsDTIicuyibPb9NBxEjE/640?wx_fmt=jpeg)

VL-Nav：语言指令、空间关系推理与视觉导航流程

VL-Nav做的是把带有空间关系的语言指令转成可执行的探索目标。系统同时读取文本、RGB图像、机器人位姿和LiDAR，视觉语言模块先进行开放词汇检测，把指令中的目标转成实例点。地图模块维护地形分析和动态占据图，再把目标点与前沿点放进同一个候选池，由神经符号评分选择下一步目标。机器人因此可以边建图边寻找与指令相关的区域，减少未知环境中的盲目探索。

项目页报告，VL-Nav已在Jetson Orin NX上部署到轮式机器人，覆盖走廊、办公室、公寓和户外四种真实环境，整体成功率达到86.3%，最长轨迹为483米。Unitree G1和Go2还展示了跨楼层导航、空间关系定位和目标视觉核验。

对家庭、园区和服务机器人来说，它适合作为语言任务入口，接入现有定位、地图和局部规划模块。

****从这些研究里看2027趋势****

我觉得今年的获奖研究更像是在完善机器人通用能力的底层环节。

一套通用能力，首先要有足够的训练效率支撑。FlashSAC、SuperMimic和Muninn关注的都不是某个具体动作，而是训练、模拟和推理本身的消耗。训练时间降下来以后，团队才有空间反复调整奖励、动作库、传感器配置和恢复策略，也才更容易把失败样本放回训练流程。对机器人来说，效率的价值不单单只是更快得到一条曲线，还在于能否支持更多轮真实试验，让策略有机会适应新的物体、姿态和扰动。

训练效率之外，数据本身也决定能力能否迁移。OmniRetarget和NeuralActuator处理的是同一个底层逻辑：机器人收到的数据不能只有图像和动作，还要包含身体差异、空间关系、接触状态和执行器状态。

任务一旦变长，状态管理就变得重要。LT-Mem把场景历史放在外部结构化记忆里，方便查询物体当前状态和过去变化；RoboTTT把长时间上下文压进可更新的参数，让策略在执行过程中快速适应；SymSkill则把谓词、操作符和运动技能组织成可调用的符号链。三个工作的实现方式不同，但本质上解决的都是同一个难点：机器人需要知道已经完成了什么、当前处于哪一步，以及失败后应该从哪里继续。

这样看来，我觉得明年的技术竞争会在能力之间的协同上。原因是机器人完成真实任务时，很少只调用一种能力，训练、感知、控制、记忆和恢复必须连续配合，任何一环跟不上，任务都很难顺利完成。今年的获奖论文已经分别完善了这些能力，明年的重点就在于它们能否真正组合起来并稳定应用。

不喜欢

知道了

微信扫一扫  
使用小程序

： ， ， ， ， ， ， ， ， ， ， ， ， 。 视频 小程序 赞 ，轻点两下取消赞 推荐 ，轻点两下取消推荐 分享 留言 收藏 听过
