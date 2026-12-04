---
title: 机器人仿真术语索引
type: index
date_created: 2026-12-04
last_updated: 2026-12-04
aliases: [机器人仿真术语, 具身纪元仿真文章术语, Robot Simulation Glossary]
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - knowledge/_sources/wechat-robot-simulation-revival.md
tags: [simulation, glossary, obsidian/moc, industry/robotics-embodied-ai]
status: active
---

# 机器人仿真术语索引

由具身纪元《深度｜被低估的仿真为什么“卷土重来”》整理，共 211 个 Entity，新增 200 个，补充 11 个已有条目。范围包括正文、图注和可辨识的图中文字，以及解释本文案例所需的技术系统名。
同义译法与缩写可通过 Entity 别名检索。每页有定义、文中用途、关联条目及原文行号。 [原文归档](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md)

只在图注或采访中出现、归属或实现细节还无法确认的术语，在对应页标为待核对。

## 仿真与真机迁移

- [[_entities/robot-simulation|机器人仿真]] — 在计算环境中推进机器人和场景状态，按需生成传感器观测，让控制器或策略反复交互。
- [[_entities/physics-simulation|物理仿真]] — 用力学模型和数值算法，依据当前状态、动作及约束计算系统随时间的变化。
- [[_entities/physics-engine|物理引擎]] — 提供动态系统建模、碰撞处理、约束求解和时间推进等通用能力的软件。
- [[_entities/simulation-environment|仿真环境]] — 向机器人或策略提供可交互的虚拟世界，包括场景、机器人、传感器，以及推进和复位接口。
- [[_entities/simulation-asset|仿真资产]] — 可被仿真器加载和使用的机器人或物体模型，可包含外观、碰撞几何、质量、惯量、关节和材料属性。
- [[_entities/simulation-scene|仿真场景]] — 某个虚拟世界中的资产实例、位置布局、相机和光照等配置。
- [[_entities/scene-generation|场景生成]] — 从描述、规则或真实观察自动布置物体、姿态和相机，并产出可加载的场景配置。
- [[_entities/geometric-reconstruction|几何重建]] — 从图片、视频或深度观测恢复物体和场景的三维形状与布局。
- [[_entities/digital-twin|数字孪生]] — 与特定真实物体或场景对应的数字模型，可按用途保留几何、关节和交互属性。
- [[_entities/scene-variants|场景变体]] — 围绕一个参考场景生成的位置、外形、物性或视觉条件不同的可执行版本。
- [[_entities/real-to-sim|Real2Sim｜真实到仿真]] — 把真实世界的观测、测量和互动数据转成可运行的仿真资产或场景。
- [[_entities/visual-real-to-sim|Visual Real2Sim｜视觉重建]] — 以图像、深度或视频恢复真实场景的外观、几何和空间布局，再在仿真中复现相机观测。
- [[_entities/physical-real-to-sim|Physical Real2Sim｜物理重建]] — 根据真实交互恢复物体运动和接触所需的参数或模型，如摩擦、刚度、关节阻尼。
- [[_entities/sim-to-real|Sim2Real｜仿真到真机]] — 把仿真中训练或测试的控制器与策略迁移到实体机器人，在真实条件下验收。
- [[_entities/sim-to-real-gap|Sim2Real Gap｜仿真与真机差距]] — 仿真与真机在观测、动力学、动作延迟和任务分布等方面的差异，可能改变策略表现。
- [[_entities/real-to-sim-to-real|Real2Sim2Real｜真机—仿真—真机]] — 用真实测量或观察构建仿真，在其中开发、训练或调试策略，再回到真机验证。
- [[_entities/agentic-real-to-sim-to-real|Agentic Real2Sim2Real｜智能体驱动的真实到仿真再回真机]] — 把场景构建、工具调用、结果检查、策略修改等环节交由智能体编排，并以运行证据推动下一轮迭代。
- [[_entities/sim-to-real-generations|Sim2Real 1.0–4.0｜仿真迁移范式分期]] — 石冠亚给出的一种研究分期，文章用第四代指向大模型智能体参与搭建与迭代的仿真研发流程。

## 几何、接触与物性

- [[_entities/geometric-representation|几何表示]] — 用可计算的数据描述形状，例如点、三角面、解析曲面或距离场。
- [[_entities/triangle-mesh|三角网格]] — 用顶点和三角面近似物体表面。网格密度、孔洞与法向会影响显示和后续处理。
- [[_entities/mesh-simplification|网格简化]] — 减少网格面片和顶点，以降低存储、渲染或碰撞处理成本。
- [[_entities/collider|碰撞体]] — 物理引擎用来判断物体能否重叠、在哪里接触的几何代理。
- [[_entities/primitive-shape|基本几何体]] — 用少量参数即可描述的形状，如球体、盒体或胶囊体，常用于低成本的碰撞处理。
- [[_entities/bounding-sphere|包围球]] — 完整包住目标物体的球，可用中心和半径快速进行重叠筛选，也可用作粗略碰撞体。
- [[_entities/bounding-box|包围盒]] — 完整包住目标物体的盒。按世界坐标轴对齐时称 AABB，允许旋转对齐目标时可用 OBB。
- [[_entities/convex-hull|凸包]] — 包含物体所有点的最小凸集合。它把凹陷和部分开口一起包进轮廓。
- [[_entities/convex-decomposition|凸分解]] — 用多个凸块近似一个凹形物体，让引擎能处理各凸块的接触。
- [[_entities/signed-distance-field|有符号距离场（SDF）]] — 给空间位置赋予到最近表面的距离，并用正负号编码内外。
- [[_entities/heightfield|高度图]] — 把平面位置映射到高度值，常用规则网格表示地形表面。
- [[_entities/physics-modeling|物理建模]] — 选定描述运动、材料、接触和边界条件的模型，定义什么状态可以计算、受什么规律控制。
- [[_entities/physical-parameters|物理参数]] — 决定物理模型响应的数值，如质量、惯量、刚度、阻尼和摩擦系数。
- [[_entities/mass-and-inertia|质量与惯量]] — 决定物体对合力及力矩的响应，转动惯量还取决于质量分布。
- [[_entities/material-model|材料模型与本构关系]] — 描述应变、应力及材料历史如何相互影响的规则，决定物体在受力和卸载时怎样变化。
- [[_entities/rigid-body-dynamics|刚体动力学]] — 在物体内部距离视为固定的假设下，计算其平移、旋转和碰撞，以及通过关节传递的力。
- [[_entities/deformable-body-dynamics|可形变体动力学]] — 把物体内部形状也作为随力和接触变化的状态，计算弯曲、拉伸或永久变形。
- [[_entities/continuum-mechanics|连续介质力学]] — 把固体或流体视为连续分布，用速度、密度和应力等场描述其运动与变形。
- [[_entities/elasticity|弹性]] — 材料受力形变、卸载后趋于恢复原状的性质。
- [[_entities/viscoelasticity|黏弹性]] — 材料同时具有弹性回复和随时间变化的耗散特征。
- [[_entities/plasticity|塑性与弹塑性]] — 塑性描述卸载后保留永久变形的行为。弹塑性模型同时表达可恢复和永久的变形。
- [[_entities/material-stiffness|材料刚度]] — 衡量产生给定变形需要多大载荷，或力对位移的局部变化率。
- [[_entities/damping|阻尼]] — 耗散运动或振动能量的效应，常用与某种相对速度相关的力来近似。
- [[_entities/friction|摩擦]] — 接触面抵抗切向滑动的相互作用，可用摩擦系数及相应接触模型计算。
- [[_entities/adhesion|黏附]] — 描述物体表面形成黏结并在分离时需要克服一定作用力或能量的现象。
- [[_entities/fluid-dynamics|流体动力学]] — 研究液体或气体在压力、黏性和外力作用下的流动。
- [[_entities/capillarity|毛细现象]] — 毛细作用由液体表面张力和润湿性质驱动，可使液体沿细孔或纤维移动。
- [[_entities/stress|应力]] — 描述材料内部单位面积上的力及方向，通常用张量表达。
- [[_entities/boundary-conditions|边界条件]] — 规定模型边界上的位移、速度、载荷或流量等条件，以限定仿真问题。
- [[_entities/joint-constraints|关节与约束]] — 用数学关系限制物体的相对运动，例如铰链只允许绕轴转动，限位限制角度范围。
- [[_entities/degrees-of-freedom|自由度（DoF）]] — 描述一个系统状态或构型所需的独立坐标数。
- [[_entities/system-identification|系统辨识（System ID）]] — 通过已知输入和观测到的系统响应估计未知模型或参数。可辨识性关心数据能否区分多个候选参数。
- [[_entities/physics-fidelity|物理保真度]] — 仿真物理行为与真实系统在指定任务和工况下的吻合程度。

## 离散化、碰撞检测与求解

- [[_entities/discretization|离散化]] — 把连续空间或时间用有限个单元、样本或时间点近似，使方程可在计算机上求解。
- [[_entities/time-stepping|时间积分与时间步]] — 用当前状态和一段时间内的动力学近似求出下一个离散时刻的状态。
- [[_entities/explicit-integration|显式积分]] — 用已知的当前或中间状态直接计算下一步，通常无需跨整系统解下一时刻的隐式方程。
- [[_entities/implicit-integration|隐式积分]] — 更新式依赖下一时刻未知状态，通常要通过解线性或非线性方程得到下一步。
- [[_entities/physics-solver|物理求解器]] — 在给定离散模型、输入与约束后，计算下一状态或所需接触力等未知量的数值算法或模块。
- [[_entities/solver-convergence|求解器收敛]] — 描述迭代结果是否逐步接近目标解，实践中常用方程或约束的残差衡量。
- [[_entities/numerical-stability|数值稳定性]] — 计算过程对离散误差和扰动的放大能否受到控制，通常还与时间步、参数和求解算法有关。
- [[_entities/conditioning|条件数与病态问题]] — 条件数衡量求解结果对输入误差的敏感程度，线性系统中常由矩阵范数及其逆的范数刻画。
- [[_entities/hessian|海森矩阵（Hessian）]] — 由目标函数的二阶偏导组成的矩阵，描述局部曲率及不同变量方向间的关系。
- [[_entities/convex-optimization|凸优化]] — 在满足相应凸性条件的目标和可行域上求解优化问题，局部最优也是全局最优。
- [[_entities/newton-method|牛顿法（Newton Solver）]] — 利用局部导数信息迭代求根或做优化。优化中常通过海森矩阵和梯度计算更新方向。
- [[_entities/projected-gauss-seidel|投影高斯–赛德尔（PGS）]] — 依次更新变量并把每次结果投影回允许范围，后续更新使用本轮已经得到的新值。
- [[_entities/preconditioned-conjugate-gradient|预条件共轭梯度（PCG）]] — 用预条件器改善系统性质，再通过共轭梯度迭代求解线性方程组，标准形式用于对称正定系统。
- [[_entities/extended-position-based-dynamics|扩展基于位置的动力学（XPBD）]] — 在基于位置的约束迭代中引入柔度和累积乘子，使约束刚度的表达更易跨时间步与迭代设置对齐。
- [[_entities/collision-detection|碰撞检测]] — 根据碰撞几何确定物体是否重叠或即将接触，通常还计算接触位置、法向等信息。
- [[_entities/continuous-collision-detection|连续碰撞检测（CCD）]] — 检查整个时间步中的扫过路径，估计是否以及何时发生接触。
- [[_entities/gjk|GJK｜凸形体相交与距离算法]] — 利用凸形体的支撑映射，在其闵可夫斯基差中逐步构造单纯形，判断相交或求分离距离。
- [[_entities/epa|EPA｜扩展多面体算法]] — 从包含原点的单纯形扩展多面体，估计凸形体重叠时的穿透深度和分离方向。
- [[_entities/contact-dynamics|接触动力学]] — 描述物体接触时如何由不能互穿、摩擦或柔顺性等规律产生力、冲量和运动变化。
- [[_entities/contact-force|接触力]] — 两个物体接触后相互传递的力，常分解为法向和切向部分。
- [[_entities/contact-penetration|接触穿透]] — 在计算中两个本应分开的物体几何占据同一空间的现象，可由时间步、模型近似或求解误差引起。
- [[_entities/penalty-contact|罚函数接触]] — 根据重叠或约束偏离程度产生恢复力或能量惩罚，促使物体分离。
- [[_entities/constraint-contact|约束式接触]] — 把接触条件写入约束问题，由求解器计算满足相应条件的约束力或冲量。
- [[_entities/barrier-contact|屏障接触]] — 在离接触不可行边界很近时让势能急剧上升，推动优化轨迹保持在可行区域。
- [[_entities/incremental-potential-contact|增量势能接触（IPC）]] — 把时间步更新与接触屏障写进一个增量势能问题，通过求解计算物体运动，并保持接触可行性。
- [[_entities/finite-element-method|有限元法（FEM）]] — 把物体划分为有限单元，用局部基函数近似位移等连续场，再组装出全局方程。
- [[_entities/material-point-method|物质点法（MPM）]] — 用随物质运动的粒子保存质量、速度和材料状态，并在背景网格上计算更新，再把结果传回粒子。
- [[_entities/smoothed-particle-hydrodynamics|光滑粒子流体动力学（SPH）]] — 无固定网格的粒子方法，通过平滑核从邻域粒子近似密度、压力等流体场。
- [[_entities/multiphysics-coupling|多物理耦合与耦合模块]] — 让不同材料、物理模型或求解器交换力、速度和形变等量，从而共同决定下一状态。Coupler 负责这类交换。
- [[_entities/unified-solve|统一耦合求解]] — 把相互作用的物理系统写成同一个离散问题，联合求出多个子系统的状态和接触量。

## 学习、控制与任务评测

- [[_entities/coding-agent|编程智能体]] — 能调用工具、修改代码和配置、执行实验并根据结果反复调整的模型系统。
- [[_entities/robot-use-agent|Robot-Use Agent｜机器人使用智能体]] — 在执行期间读机器人状态并直接下达动作、目标位姿或控制程序的智能体。
- [[_entities/robot-development-agent|Robot-Dev Agent｜机器人开发智能体]] — 在开发阶段构造环境、产生示范、训练或修订控制策略的智能体。开发完成后可部署独立的实时策略。
- [[_entities/robot-foundation-model|机器人基础模型]] — 在较广的数据和任务上训练、可适配多个机器人任务的模型。可负责规划、感知或动作生成。
- [[_entities/vision-language-model|视觉语言模型（VLM）]] — 联合处理图像和文本的模型，可按视觉上下文识别物体、解释任务或判断结果。
- [[_entities/vision-language-action-model|视觉语言动作模型（VLA）]] — 依据图像、语言指令和可能的本体观测生成机器人动作的模型。
- [[_entities/zero-shot-transfer|零样本执行与迁移]] — 在指定目标任务或条件上，直接应用已有模型或策略而无任务专门适配样本的能力。
- [[_entities/reinforcement-learning|强化学习（RL）]] — 策略从环境交互获得奖励，通过优化长期回报改进选择动作的方式。
- [[_entities/online-rl|在线强化学习]] — 训练期间用正在运行的策略或相关行为策略持续与环境交互，采集新经验用于更新。
- [[_entities/rl-post-training|仿真强化学习后训练]] — 已有预训练或模仿学习策略之后，进一步在仿真任务中用交互反馈更新策略。
- [[_entities/supervised-fine-tuning|监督微调（SFT）]] — 在预训练模型上使用带目标标签或专家动作的样本进行监督训练，使模型适配指定任务。
- [[_entities/behavior-cloning|行为克隆（BC）]] — 把专家示范中的观测和动作配对，用监督学习训练策略预测专家动作。
- [[_entities/robot-demonstration|机器人示范]] — 记录如何完成任务的动作或轨迹，可来自人类遥操作、脚本、规划器或其他策略。
- [[_entities/rl-environment|强化学习环境]] — 一个可反复交互的训练系统，接收动作，返回观测、奖励和终止信息，并支持复位。
- [[_entities/task-distribution|任务分布与多样性]] — 描述训练或测试如何抽取任务、物体、初始布局和其他条件，以及它们出现的频率。
- [[_entities/reward-function|奖励函数]] — 把动作或状态结果转成数值反馈，训练用它衡量哪种行为更有利于长期目标。
- [[_entities/reward-hacking|奖励投机]] — 策略找到能获得高奖励、却偏离设计者实际目标的行为。
- [[_entities/success-criterion|成功判据]] — 将完成目标转成可检查规则。例如插销进入指定深度并保持一段时间，成功率是规定试验集合中满足规则的比例。
- [[_entities/task-verifier|任务验证器]] — 按任务约定检查过程或结果是否合格，可用规则、模拟器内部状态或独立模型实现。
- [[_entities/visual-verifier|视觉验证器]] — 从图像或视频判断任务是否成功、是否部分完成或是否发生错误。
- [[_entities/simulation-benchmark|仿真评测与基准]] — 固定任务、初始条件分布、评分方式和运行设置，使策略或系统可以对照评估。
- [[_entities/simulation-safety-testing|仿真安全测试]] — 在受控的虚拟环境中检查碰撞、越界、恢复失败等危险行为及其触发条件。
- [[_entities/environment-reset|环境复位]] — 结束或截断一段交互时，将机器人、对象和任务逻辑恢复到指定或采样得到的初始状态。
- [[_entities/state-transition|状态转移]] — 状态是用于表示当前系统的内部量，状态转移描述施加动作和外力之后它如何变化。
- [[_entities/state-machine|状态机]] — 用有限状态和触发条件表达阶段及其转换，如“未抓取→已抓取→已放置”。
- [[_entities/controller|控制器与底层运动控制]] — 根据目标和系统观测输出驱动命令，以控制姿态、速度、力或轨迹。文章用 System 0 指较底层的动作控制层。
- [[_entities/motion-planning|任务规划与运动规划]] — 任务规划确定步骤及顺序，运动规划求可执行的路径或动作序列，两层都可在仿真场景测试。
- [[_entities/dexterous-manipulation|灵巧操作]] — 在接触状态持续变化时精确操作物体，通常涉及手指或夹爪协调、施力和实时纠偏。
- [[_entities/open-loop-experiment|开环实验]] — 施加预定的控制输入并观察响应，实验期间的输入不由观测反馈实时调整。
- [[_entities/muscle-moment-arm|肌肉力臂]] — 关节轴到肌肉拉力作用线的有效距离，决定给定肌肉张力能产生多大关节转矩。
- [[_entities/autoresearch-loop|自动研究闭环]] — 让系统分析失败、提出改动、执行实验并用评测反馈继续迭代。RSI 在图中表示改进结果再进入下一轮。
- [[_entities/classical-control|经典控制]] — 利用系统模型、反馈规则或者优化器设计控制器，如线性反馈或基于模型的控制。
- [[_entities/reduced-order-model|降阶模型]] — 用更少的自由度或状态近似原来复杂的动力学，保留任务关心的主要行为。
- [[_entities/augmented-simulation|增强仿真]] — 在基础物理仿真上叠加真实世界重建、学习残差等机制，使指定任务的状态和响应更接近目标条件。
- [[_entities/learned-residual|学习残差]] — 用数据拟合基准模型与目标输出之间的差值，可修正状态转移、作用力或输入动作。

## 可微物理、渲染与训练基础设施

- [[_entities/spring-mass-model|弹簧–质点模型]] — 用离散质量点及相连弹簧近似形变，常给连接加入阻尼，让系统逐渐耗散能量。
- [[_entities/learning-based-physics|基于学习的物理]] — 在物理仿真的某一环节引入统计学习，例如学习表征、辨识材料参数、预测状态或加速数值求解。
- [[_entities/representation-learning|表征学习]] — 从观察数据学习供下游使用的编码，例如把图像转换成紧凑状态、粒子表示或可识别的结构。
- [[_entities/learned-dynamics|学习式动力学]] — 用观察到的交互轨迹训练模型，让它根据当前状态和动作预测下一状态或其变化。
- [[_entities/neural-solver|神经求解器]] — 用神经网络完成或辅助数值求解，例如预测初值、修正迭代步骤或近似求解映射。
- [[_entities/differentiable-simulation|可微仿真]] — 能计算或近似计算仿真输出或目标对输入、参数和控制动作的导数，从而支持梯度优化。
- [[_entities/differentiable-interface|仿真可微分接口]] — 为外部优化器提供指定变量的仿真导数。
- [[_entities/gradient|梯度]] — 标量目标对各输入变量的一阶偏导组成的向量。反向传播用链式法则逐步计算这些敏感度。
- [[_entities/automatic-differentiation|自动微分]] — 按程序的基本运算应用链式法则，自动构建导数计算。
- [[_entities/motion-tracking|动作跟踪]] — 给定随时间变化的参考轨迹，控制机器人姿势和速度尽量跟随它。
- [[_entities/synthetic-data|仿真合成数据]] — 用程序或仿真器生成的数据，包括图像、深度、标签、控制动作和轨迹。
- [[_entities/rendering-engine|渲染与渲染引擎]] — 把场景状态和相机模型转成图像、深度或分割图等观测的计算模块。
- [[_entities/generative-visual-simulation|生成式视觉仿真]] — 用生成模型合成场景观测或视觉序列，可作为廉价的高层环境近似。
- [[_entities/sensor-simulation|传感器仿真]] — 根据场景状态生成相机、编码器或其他传感器会返回的观测，可纳入噪声、遮挡和延迟。
- [[_entities/tactile-rendering|触觉渲染]] — 把接触和形变转换成压力阵列或视触觉图像等传感观测。
- [[_entities/three-dimensional-gaussian-splatting|三维高斯泼溅（3DGS）]] — 用位置、尺度、方向、透明度和颜色等参数化的三维高斯表示场景，在相机平面投影并合成图像。
- [[_entities/batch-rendering|批量渲染]] — 在同一次或一起调度的计算中生成多个环境、相机或视角的画面。
- [[_entities/simulation-throughput|仿真吞吐量与帧率]] — 度量单位时间完成的仿真步、交互样本或图像数量。帧率需要说明是单相机还是全部并行环境合计。
- [[_entities/parallel-simulation|大规模并行仿真]] — 同时推进多个可以独立更新的环境，利用 CPU 核、GPU 或多设备批量生成交互数据。
- [[_entities/heterogeneous-simulation-batch|异构仿真批次与填充]] — 将不同机器人、约束数或接触量的环境放入同一批次。按最大规模对齐会在较小实例中产生空位或额外工作。
- [[_entities/gpu-kernel|GPU 内核与算子]] — 在 GPU 上并行执行的计算函数。较大的算子可由一个或多个内核实现。
- [[_entities/device-transfer|设备间数据传输与访存]] — 访存指读写内存，设备间传输指状态或图像在 CPU、GPU 或其他设备之间移动。二者都会占用带宽和等待时间。
- [[_entities/simulation-backend|仿真后端与统一任务接口]] — 后端实际执行物理计算或渲染。统一的任务接口把观测、动作、复位和奖励约定在同一层。
- [[_entities/action-chunk|动作块]] — 策略一次预测连续多个控制步的动作，让环境在下一次调用模型前执行其中一段。
- [[_entities/on-demand-observation|按需观测]] — 在策略确实需要新观测时才计算相机图像等传感器输出，其他步骤可只更新物理。
- [[_entities/rollout-collector|Rollout Collector｜交互经验采集器]] — 负责运行策略和环境，把观测、动作、奖励等信息记录成交互轨迹。
- [[_entities/policy-learner|Learner｜策略学习器]] — 从采集器或经验缓冲区取数据，计算学习目标并更新模型参数。
- [[_entities/policy-inference|策略推理]] — 用当前模型和观测计算下一步动作或动作序列的过程。
- [[_entities/hybrid-pipeline|混合流水线与计算交叠]] — 把不同计算阶段分配给可并发的资源或环境批次，在一批等待推理时推进其他独立的计算。
- [[_entities/feature-slimming|仿真功能精简]] — 移除训练流程用不到的视窗、观测或附加计算，保留策略和评测实际依赖的功能。
- [[_entities/profiling|性能剖析（Profiling）]] — 测量各模块运行时间、资源占用和等待关系，定位限制端到端性能的环节。
- [[_entities/simulation-training-infrastructure|仿真训练基础设施]] — 支撑仿真、观测生成、采集、学习、存储、调度和评测的一整套系统。

## 仿真引擎、框架与研究项目

- [[_entities/omni-physics|NVIDIA Omni Physics]] — NVIDIA Omniverse 中的物理仿真组件及开发工具，提供刚体、关节和碰撞等配置能力。
- [[_entities/mujoco|MuJoCo｜机器人动力学引擎]] — 面向多关节系统和接触仿真的物理引擎，常用于机器人控制、学习和实验。
- [[_entities/mjx-jax|MJX-JAX｜MuJoCo 的 JAX 后端]] — 将 MuJoCo 的一部分仿真计算提供为 JAX 运算，可按支持范围使用 JIT、批处理与自动微分。
- [[_entities/mujoco-warp|MuJoCo Warp｜MuJoCo 的并行 GPU 后端]] — 用 NVIDIA Warp 实现的 MuJoCo GPU 仿真后端，面向批量机器人动力学计算。
- [[_entities/newton-physics|Newton Physics｜机器人仿真引擎]] — 面向机器人学习的 GPU 物理引擎，内有多种求解后端。
- [[_entities/genesis-world|Genesis World｜具身仿真平台]] — 为机器人和具身学习提供场景、物理求解、GPU 并行和传感器等能力的仿真平台。
- [[_entities/isaac-gym|Isaac Gym｜GPU 并行仿真训练工具]] — NVIDIA 面向机器人学习的 GPU 仿真方案，强调让大量环境在 GPU 上运行并与训练张量衔接。
- [[_entities/isaac-lab|Isaac Lab｜机器人学习框架]] — 用于定义机器人任务、环境、传感器、训练和评测的框架，借助底层后端推进仿真。
- [[_entities/steel-solver|Steel｜Newton 的关节刚体求解器]] — Skild AI 与 NVIDIA 合作开发并接入 Newton 的 GPU 求解器，针对关节机构、刚体与接触的规模化仿真。
- [[_entities/eden-simulation|Eden｜基于 Genesis 的机器人学习框架]] — 把机器人场景、环境接口、训练配置和奖励等组织为可检查任务定义的框架，底层使用 Genesis。
- [[_entities/urdf|URDF｜机器人描述格式]] — 常用的 XML 机器人描述格式，可声明连杆、关节、惯量、视觉和碰撞几何。
- [[_entities/urdf-studio|URDF Studio｜文中可交互场景示例]] — 文章把它标注为生成可交互厨房仿真环境的工具。这里的交互至少涉及场景中物体与关节的可操作表示。
- [[_entities/bfemp|BFEMP｜基于屏障接触的 MPM–FEM 耦合]] — 通过粒子–网格间的屏障摩擦接触，将 MPM 和 FEM 纳入同一变分时间步问题的研究方法。
- [[_entities/medial-ipc|Medial IPC｜用中轴弹性加速增量势能接触]] — 利用基于中轴的几何表示构造适于接触计算的弹性模型，以减少精细网格带来的求解开销。
- [[_entities/dynamic-duo-fem-mpm|A Dynamic Duo｜FEM 与 MPM 多时间步耦合]] — 把有限元和物质点仿真通过界面接触约束耦合，并根据各子系统的需要采用不同步长。
- [[_entities/gigascale-mpm|Gigascale MPM｜稀疏分布式物质点仿真]] — 使用分层稀疏网格、跨节点分区和动态负载平衡扩展超大规模 MPM。
- [[_entities/robogen|RoboGen｜生成式仿真机器人学习]] — 用大模型生成任务、构建仿真场景并选择或生成技能训练过程的研究框架。
- [[_entities/cleo|Cléo｜机器人开发智能体研究]] — 在仿真中搭建环境、生成示范和开发策略，再把可快速执行的控制策略部署到机器人上的项目。
- [[_entities/real2worlds2real|Real2Worlds2Real｜智能体构建场景并开发策略]] — 从真实观测构建可交互数字孪生，再扩展场景变体。智能体依据渲染与交互结果改进环境和策略。
- [[_entities/phystwin|PhysTwin｜可形变物体的物理重建]] — 从少量真实视频重建可形变物体的外观和形状，并结合交互信号估计模型内的物理参数。
- [[_entities/robocraft|RoboCraft｜用图网络预测弹塑性材料]] — 把 RGB-D 观测变成粒子图，用图神经网络学习材料受动作后的状态，并用于规划操控。
- [[_entities/robocook|RoboCook｜多工具长程弹塑性操作]] — 为多种工具建立数据驱动的材料动态模型并规划多步操作，用于面团等弹塑性物体。
- [[_entities/supermimic|SuperMimic｜可微世界模型驱动的人形控制]] — 先在仿真中收集人形状态转移，再拟合可微动力学模型，从模型内短程预测传播梯度以优化动作跟踪策略。
- [[_entities/tensororbit|TensorOrbit｜交互式学习动力学案例]] — 据原文采访，系统接收初始场景及末端动作等输入，预测物体的运动与形变。
- [[_entities/unilab|UniLab｜异构机器人 RL 架构]] — 将并行物理仿真和策略学习分配给合适硬件的训练架构，项目展示 CPU 仿真配合 GPU 学习。
- [[_entities/gs-playground|GS-Playground｜高速视觉仿真研究]] — 将并行物理计算与批量高斯泼溅渲染同步，以便为机器人学习生成视觉观测。
- [[_entities/rlinf|RLinf｜大规模强化学习基础设施]] — 可组织环境交互、采集、模型推理和学习的强化学习系统，支持具身任务工作流。
- [[_entities/behavior-benchmark|BEHAVIOR／BEHAVIOR-1K｜家居活动仿真基准]] — 以人类日常活动为目标的具身智能任务基准，用交互式仿真、场景和任务规范评估机器人。
- [[_entities/openpi-comet|Openpi Comet｜BEHAVIOR 挑战赛策略]] — 围绕 BEHAVIOR 挑战赛开发的机器人策略方案，原文系统实验使用了标为 OpenPI Comet 3B 的配置。
- [[_entities/robofinals-rl-environments|RoboFinals RL Environments｜光轮的强化学习环境]] — 光轮面向策略训练和评测提供的可交互仿真任务环境集合。
- [[_entities/astra-robotics|GPT-6 Astra｜文中的机器人视觉与工具使用模型]] — 文章把 Astra 作为可理解视觉信息、生成代码并调用工具的模型案例，作者项目页还展示了真机机械臂操作。

## 配图与术语边界

- [[_entities/discrete-elastic-rods|离散弹性杆（DER）]] — 把细长杆的中心线离散成段，并用弯曲、扭转等能量约束近似其变形。
- [[_entities/dep-mpo|DEP-MPO｜图中的肌肉控制实验标签]] — 原文人体运动图中用于标记控制实验的组合名称。DEP 指差分外在可塑性，用于产生探索动作。MPO 指最大后验策略优化，用于更新策略。
- [[_entities/physical-constraint|物理约束]] — 用于限定仿真状态或运动的数学条件，可来自关节、长度限制、边界或物体接触。
- [[_entities/simulation-state|仿真状态]] — 仿真器用来描述系统的内部量，例如位置、速度、材料状态与接触信息。
- [[_entities/task-success-rate|任务成功率]] — 指定任务与测试条件下，满足成功判据的试验占全部有效试验的比例。
- [[_entities/simulation-evaluation|仿真评估]] — 按指定协议运行策略，测量成功、风险、耗时或错误类型，解释模型不同版本的行为变化。
- [[_entities/verification-testing|仿真验证与质量检查]] — 检查仿真环境和实现是否符合设计要求，包含单场景案例、数值行为检查与改动前后回归。
- [[_entities/evaluation-reproducibility|评测可复现性]] — 在声明版本、初始状态、随机性、设备和评分规则的条件下，能够按同一协议得到可比较结果。
- [[_entities/backpropagation|反向传播]] — 沿计算图把后续目标对中间值的导数逐层传回初始参数或动作，计算优化所需梯度。
- [[_entities/gpu|图形处理器（GPU）]] — 能并行执行大量数值运算的处理器，在这里用于仿真、图像渲染或训练模型。
- [[_entities/rendered-frame-rate|渲染帧率]] — 单位时间生成的图像帧数，既可按单相机报告，也可按多相机或多场景合计。
- [[_entities/simulation-compiler|仿真编译器]] — 将仿真或训练计算转换为目标硬件可执行程序，并能做算子融合、专门化或内存布局优化。
- [[_entities/robotics-deployment|机器人真机部署]] — 把策略与传感器、控制器和安全逻辑集成到实体机器人，并验证其在实际任务中的表现。
- [[_entities/porous-absorption|多孔介质吸水]] — 液体进入纸纤维等多孔材料并在其中输运，受到润湿、孔隙结构和毛细力影响。
- [[_entities/large-language-model|大语言模型（LLM）]] — 以文本与代码等序列建模为核心、能执行指令并生成内容的模型。
- [[_entities/physical-representation|物理表征]] — 把真实世界中要仿真的对象、状态、材料规律和约束抽象成可计算数据与模型。
- [[_entities/recursive-self-improvement|递归自我改进（RSI）]] — 让系统应用本轮试验结果，更新自己的工具、策略或研究流程，从而影响后续迭代。
- [[_entities/actuator-dynamics|执行器与本体动力学]] — 机器人本体受到驱动和外力时的运动关系，涉及连杆惯量、关节摩擦、执行器响应等量。
- [[_entities/kimi-k31-pro|Kimi K3.1 Pro｜仿真排查案例模型]] — 原文用于举例的模型，报道它根据开环试验排查人体运动仿真中的动力学，而后重新训练控制器。
- [[_entities/liber-zero|Liber-0｜线上仿真评测案例模型]] — 原文所述 LiberAI 线上具身操作评测中的模型，用户交互轨迹被用于分析失败和更新训练配置。
- [[_entities/nvidia-isaac-platform|NVIDIA Isaac｜机器人仿真与学习工具体系]] — NVIDIA 面向机器人开发的工具体系名称。文中的配图把 Isaac 列为基于物理的仿真案例，正文另点名 Gym 和 Lab。

## 已有 Entity 的仿真用法

- [[_entities/Action|动作（Action）]] — 策略发出的控制输入，可为关节目标、力矩或末端位姿增量。仿真环境收到动作后推进物理，动作与底层命令之间可能还有控制器。
- [[_entities/Observation|观测（Observation）]] — 相机和传感器向策略提供的输入。仿真内部可用完整状态计算奖励，部署策略应接收真机可获得的对应观测。
- [[_entities/PolicyModel|策略（Policy）]] — 策略根据观测产生动作或动作分布。仿真开发可以使用计算较重的工具，部署策略需要满足真机实时控制要求。
- [[_entities/Trajectory|轨迹（Trajectory）]] — 按时间记录状态、观测、动作、奖励等字段。一次 rollout 可以从这些序列重现评测，也可用轨迹差做物性辨识。
- [[_entities/ImitationLearning|模仿学习（IL）]] — 可以从真实遥操作、程序或仿真专家示范学习。原文讨论用大规模模仿学习初始化策略，再用仿真交互进行 RL 后训练。
- [[_entities/Rollout|策略交互试跑（Rollout）]] — 在仿真或真机中运行策略，从初始条件推进若干步并记录交互轨迹。它可以用于采集、评测和训练。原文的 rollout latency 指特定采集系统的平均单步耗时。
- [[_entities/Calibration|标定（Calibration）]] — 用独立测量对齐仿真与真机的几何、相机、传感器或动力学参数。标定材料和执行器时，可以改变施力条件后再验证响应。
- [[_entities/Latency|延迟（Latency）]] — 区分实际控制链路的观测到执行延迟，以及仿真采集链路的单步耗时。前者改变真实闭环行为，后者影响训练效率。
- [[_entities/Gripper|夹爪（Gripper）]] — 仿真中需要描述指面碰撞形状、开合关节和驱动特性。夹持稳定性还受到法向力、摩擦及被抓物形变影响。
- [[_entities/EndEffector|末端执行器（End Effector）]] — 仿真机器人末端常配夹爪等工具。文中的交互模型可接收末端轨迹及夹爪开合来预测场景变化。
- [[_entities/CoordinateFrame|坐标系（Coordinate Frame）]] — 仿真场景需要统一世界、相机、机器人基座和资产局部坐标。图中的空间坐标线供定位与对齐真实布局。

## 关联连接

- [[news/2026-12-03-robot-simulation-revival|原文要点与案例]]
- [[_sources/wechat-robot-simulation-revival|原文来源卡]]
- [[_concepts/robot-contact-model-solver-and-sim2real-gap|接触模型、求解器与 Sim2Real 差距]]
- [[robotics-embodied-ai/02-technology-and-products|具身智能技术与产品]]
