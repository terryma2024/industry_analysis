---
source_id: "SRC-robotics-813"
title: "Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation"
source_type: "preprint"
publisher: "Gu et al. / arXiv"
source_date: "2026-11-23"
url: "https://arxiv.org/html/2611.31098v1"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:14:15+00:00"
tags:
  - raw/source
  - source-type/preprint
  - evidence/s
aliases:
  - SRC-robotics-813
---
# Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation

## Real2Worlds2Real: Scaling Self-Improving Agentic Real2Sim2Real for Robot Manipulation

Jinzhong Gu Jiakai Chen Xinyi Cao Yan Shen Hangke Sui Shutian Zheng Affiliation: University of Illinois Urbana-Champaign Carnegie Mellon University    Xiang Xiao Affiliation: University of California, Berkeley NVIDIA    Haoran Lu    Fan Xu    Lu Shi Affiliation: University of California, Berkeley NVIDIA    Daochen Shi Affiliation: University of California, Berkeley NVIDIA    Ruihua Zhang Affiliation: University of California, Berkeley NVIDIA    Wei Zhan    Masayoshi Tomizuka    Ruihai Wu    <sup>*</sup> Equal contribution. Lead author at NVIDIA. Corresponding author.

###### Abstract

Scaling robot manipulation learning remains challenging due to the high cost of collecting real-world interaction data. Real-to-Sim-to-Real (Real2Sim2Real) offers a promising route by enabling policy learning in simulation grounded in real-world observations, yet scaling this paradigm across diverse tasks and physical interactions remains difficult. We introduce Real2Worlds2Real, a self-improving agentic framework that integrates scalable simulation-world construction with policy development. Given limited visual observations and task descriptions, its tool-orchestration harness constructs faithful digital twins and expands them into diverse, physically executable digital cousins. The agent adaptively selects tools and revisits construction decisions, using visual and execution feedback to refine geometry and physical behavior. Building on these worlds, the agent orchestrates policy development by coordinating data generation, policy learning, and refinement based on task requirements and simulation rollout feedback. Across both stages, the agent distills validated procedures into reusable skills that guide subsequent tasks. Experiments demonstrate improved world fidelity and successful real-world policy transfer, with performance gains from increasing world diversity and interaction-data volume. Skill reuse further improves world-building efficiency and long-horizon task success. Project website: [real2worlds2real.github.io](https://real2worlds2real.github.io/).

![[Uncaptioned image]](https://arxiv.org/html/2611.31098v1/astra_teaser.png)

Figure 1: Overview of Real2Worlds2Real. An Astra-powered agentic framework connects world construction and policy development in an end-to-end Real2Sim2Real pipeline. It iteratively constructs and refines faithful digital twins and diverse, physically executable digital cousins, enabling scalable data generation and policy learning in simulation. The resulting policies are then deployed on real robots.

## 1 Introduction

Recent advances in robotic foundation models, including vision-language-action (VLA) policies [^28] [^3] [^2] and world-action models (WAM) [^4] [^27] [^57], have demonstrated the importance of large and diverse data for generalizable robot manipulation. Yet collecting such data on physical robots remains costly, requiring substantial human effort for teleoperation, supervision, and repeated scene setup and resets. These costs make it difficult to cover the breadth of manipulation tasks needed for generalization. Real2Sim2Real offers a promising way to overcome this bottleneck. By grounding simulation in limited real-world observations, this paradigm offers the potential to scale both the diversity of training environments and the volume of robot interaction data, supporting policies that transfer to the real world.

Recent work has enabled the construction of visually realistic, interactive simulation environments from real observations [^16] [^48] [^22] [^20] [^21], while automated scene generation and digital-cousin synthesis have expanded their diversity [^11] [^44] [^5] [^35]. However, scaling Real2Sim2Real requires more than generating additional scenes. Simulation worlds must faithfully reproduce task-relevant appearance and physical interactions while supporting diverse, physically meaningful variations that remain executable. Beyond world construction, effective robot learning also requires adapting data generation and policy refinement to different tasks, using failures observed in simulated rollouts to guide subsequent policy improvements. Together, these challenges motivate adaptive, feedback-driven approaches to both world building and policy development.

We introduce Real2Worlds2Real, a self-improving agentic Real2Sim2Real framework that transforms limited real-world observations into faithful digital twins and diverse, physically executable digital cousins for scalable robot policy development (Fig. 1). For simulation-world construction, a *tool-orchestration harness* enables a general-purpose agent to adaptively coordinate world building across diverse scenes and physical interactions. Guided by visual and execution feedback, the agent iteratively identifies and corrects errors in scene geometry and physical behavior. Successful correction procedures can be distilled into reusable skills, allowing experience from previous scenes to guide subsequent world building. Starting from RGB images or videos, the agent reconstructs a scene-level digital twin that faithfully captures the real-world appearance and spatial structure. It then creates a diverse family of digital cousins by introducing variations at both the object and scene levels, while ensuring that the resulting environments remain plausible and suitable for the intended manipulation tasks. Beyond rigid objects, our framework supports the generation and physics-based simulation of articulated and deformable objects, enabling realistic robot interactions across a broader range of manipulation scenarios. To further improve physical fidelity, when interaction recordings are available, the harness compares simulated rollouts with observed real-world motion, using their discrepancies to calibrate physical parameters. These capabilities enable high-fidelity simulation world building to scale across diverse scenes and physical interactions without scene-specific human intervention.

Building on the simulation worlds, Real2Worlds2Real employs agentic tool orchestration for robot policy development. Rather than following a fixed training pipeline, the agent adaptively selects tools and learning strategies based on task requirements and available demonstrations. It can synthesize executable control programs through tool-assisted grasp and motion planning, train reinforcement learning policies with agent-designed rewards, or employ model predictive control for online planning. These methods can directly execute tasks or generate demonstrations across diverse simulation environments for training visuomotor policies through imitation learning. Through simulated rollouts, the agent evaluates policy performance and uses failure feedback to guide further data generation and policy refinement, iteratively improving the resulting policies. Across iterations, validated development procedures are distilled into reusable skills, allowing accumulated experience to guide policy development on subsequent tasks.

We evaluate Real2Worlds2Real across diverse manipulation scenes and physical interactions, assessing both the quality of simulation worlds and their effectiveness for robot policy learning. Real-robot experiments demonstrate that policies trained in simulation successfully transfer to physical robots. World-quality evaluations show that constructed worlds faithfully reproduce real-world appearance and physical interactions. We further identify two complementary scaling trends: increasing interaction data improves policy performance, while increasing world diversity enhances policy generalization under a fixed interaction-data budget. Finally, we demonstrate self-improvement in both world building and policy development, showing that reusing skills from previous tasks reduces world-building token consumption and improves long-horizon task success.

To summarize, our contributions are threefold:

- We introduce Real2Worlds2Real, a scalable Real-to-Sim-to-Real framework that constructs faithful digital twins and diverse digital cousins from limited real-world observations for agent-orchestrated policy development.
- We develop *agentic tool-orchestration workflows* for both world building and policy development, enabling iterative refinement through feedback and cross-task self-improvement through skill reuse.
- We demonstrate the transfer of simulation-developed policies to real robots, validate the visual and physical fidelity of constructed worlds, and reveal scaling trends in world diversity and interaction-data volume.

## 2 Related Work

### 2.1 Real-to-Sim Scene Generation

Reconstruction-based digital twins. Mesh- and Gaussian-based methods reconstruct photorealistic digital twins from real captures [^48] [^43] [^16] [^21] [^20], but often require markers for metric alignment [^16] [^21] [^20] or manual segmentation, articulation, and assembly [^48] [^20], with default or hand-tuned physics. PhysTwin [^22] and subsequent work [^61] identify deformable dynamics from interaction videos, but require calibrated multi-view RGB-D capture and operate per object. These approaches primarily reconstruct individual twins rather than diverse world distributions.

Generative expansion and digital cousins. Digital-cousin methods scale scene generation by retrieving or generating assets that preserve observed semantics and layouts while varying geometry and appearance [^11] [^44] [^35]. Other methods infer articulation [^8] [^29], lift images to 3D [^7], or generate scenes from text [^56] [^54]. Typically organized as fixed pipelines with geometric checks or physics settling, these systems offer limited mechanisms for revisiting upstream errors in scale or support geometry, while assigning physical parameters through defaults or VLM priors.

Agentic and self-improving construction. Agentic Real2Sim [^5] constructs episodic twins from recordings using stage critics and grasp refinement; ARSTAG [^30] coordinates agents from one image and resamples layouts after failed rollouts. Both retain fixed stage graphs and toolsets without identifying rigid-body physics from real observations. Built on agents that accumulate skills [^50], refine rewards [^37], or improve code [^59] [^60] [^40], Real2Worlds2Real dynamically orchestrates tools, verifies worlds through task execution and real-observation replay, and retains newly authored, validated skills across scenes.

### 2.2 Real2Sim2Real Policy Learning

Simulation scales training beyond costly real-world demonstrations. MimicGen and related methods augment demonstrations via object-centric adaptation and skill recombination [^38] [^14] [^23] [^51] [^32]. RoboGen [^54] and GenSim2 [^18] generate tasks and supervision through planning and RL, while agentic frameworks automate trajectory discovery through hybrid solvers and skill exploration [^15] [^64]. ARSTAG [^30], DREAM [^46], and DexAgent [^53] reconstruct task-specific simulations to generate demonstrations using state-based experts, task-and-motion planning, or human-motion guidance. Real2Worlds2Real instead couples diverse, physically grounded worlds with agent-orchestrated data generation, studying how world diversity and data scale affect policy performance and generalization.

![Refer to caption](https://arxiv.org/html/2611.31098v1/figures/self_improvement.png)

Figure 2: Self-improvement through evolving reusable skills. Both world-building and policy skills improve through feedback. Their reuse and composition enable new skills and tasks, further driving continual system self-improvement.

![Refer to caption](https://arxiv.org/html/2611.31098v1/real2sim_workflow_v11.png)

Figure 3: Agentic simulation world building in Real2Worlds2Real. Guided by built-in skills, the agent adaptively selects tools to reconstruct digital twins, generate task-consistent digital cousins, and infer and refine physical parameters. Visual and execution feedback guide iterative refinement, while effective world-building strategies are distilled into personal skills for reuse across tasks.

## 3 Method

Real2Worlds2Real is an agentic, self-improving Real-to-Sim-to-Real framework that integrates scalable simulation-world construction with robot policy development. As illustrated in Figure 2, execution feedback guides refinement across world construction and policy development, while effective procedures are distilled into reusable skills for future tasks. Given RGB images or videos and a language description of a manipulation task, the agent first uses a skill-guided tool-orchestration harness to adaptively construct and refine simulation worlds (Sec. 3.1). As shown in Figure 3, it reconstructs a faithful digital twin and expands it into diverse, physically executable digital cousins, iteratively validating and refining their geometry and physical behavior (Sec. 3.2). Building on these worlds, the agent orchestrates policy development and refinement in simulation for deployment on real robots (Sec. 3.3).

### 3.1 Agentic World-Building Self-Improvement

We describe how the harness guides world-building decisions, supports iterative verification and refinement through visual and execution feedback, and preserves experience gained through refinement for reuse across future tasks.

##### Skill-Guided Agentic Orchestration.

The harness provides a general-purpose coding agent with a shared workspace that maintains the evolving scene and results from previous operations. This allows the agent to adapt its world-building decisions as construction progresses. To guide this process, the harness organizes reusable procedural knowledge into three levels. *Core Principles* guide the agent to prioritize task requirements, distinguish observed properties from inferred ones, and verify generated results against the available evidence. *Task Workflows* define high-level procedures, constraints, and acceptance requirements for world-building stages such as digital-twin reconstruction or digital-cousin generation. *Specialized Skills* provide focused guidance for particular operations, including geometric reconstruction, articulation modeling, and physical simulation. At task initialization, the agent receives the core principles and the relevant task workflow, and consults specialized skills as needed based on task requirements and execution feedback. Together, these levels guide the agent’s decisions without prescribing a fixed sequence of tool calls.

##### Execution-Grounded Refinement and Verification.

During world building, the agent iteratively refines candidate worlds using visual and execution feedback. It compares rendered views with real-world observations to identify visual discrepancies, while simulated interactions reveal failures in physical behavior. The harness also guides these refinements through explicit task constraints. For example, an articulated digital twin must represent the necessary parts and joint relationships. The harness validates candidate worlds through task-specific simulation checks, such as joint motion, contact behavior, and deformation integrity, requiring evidence consistent with the current scene assets. When validation fails, the agent uses the diagnostics to revise relevant assets or physical parameters and reruns the checks.

##### Experience Distillation and Skill Reuse.

The experience gained during world building can also help the agent handle similar problems in future tasks. Guided by the core principles, the agent reviews execution records and distills effective construction and refinement procedures into *personal skills*. These skills describe how a problem was identified and resolved, along with the evidence supporting the correction. They may also describe when a procedure is applicable and how it may be adapted to new scenes. Personal skills are maintained separately from built-in skills and can be saved and loaded through the coding client’s native capabilities. In subsequent tasks, the agent can refer to relevant personal skills and adapt the procedures to the new scene.

### 3.2 Scalable Simulation World Building

As shown in Figure 3, Real2Worlds2Real uses the tool-orchestration harness to build diverse simulation worlds while preserving task-relevant geometry and physical interactions. The agent reconstructs digital twins, expands them into families of digital cousins, and iteratively validates and refines them through rendering and simulation feedback.

#### 3.2.1 Scene Reconstruction

Given visual observations and a manipulation task, the agent reconstructs manipulable objects as editable 3D assets. It writes and iteratively refines Blender scripts to model object geometry and task-relevant interaction structures, such as articulated parts, joints, and deformable surfaces. When additional geometric cues are available, the agent can further use object masks and depth estimates to constrain visible geometry, calibrated multiview observations to refine parameterized models through silhouette fitting, and known-size references to establish metric scale.

The surrounding environment is reconstructed separately using meshes, Gaussian splats [^25], or their combination. For visually complex backgrounds with sufficient image coverage, Gaussian splats preserve detailed appearance without explicitly modeling every surface, while meshes provide collision geometry for contact surfaces, such as tables and obstacles. When the Gaussian background contains a manipulable object, the harness removes splats around the object’s original location. The agent then checks rendered views for residual artifacts or missing background content, adjusting the removal region or reconstruction as needed. The resulting editable scene provides the basis for digital-cousin generation and physics simulation.

#### 3.2.2 Digital Cousins

Starting from the reconstructed digital twin, the agent generates object-level variations by modifying the geometry, appearance, and material properties of task objects, while keeping the original twin as a reference. These variations retain task-relevant interaction structures, including joint types, link connectivity, and control roles for articulated objects, as well as attachment relationships for deformable objects. Alternatively, when suitable assets are available, the agent can retrieve them from existing libraries [^31] [^34].

At the scene level, the agent further expands diversity by combining object-level cousins with variations in scene layout, background appearance, and lighting. For layout variations, the agent identifies important spatial and functional relationships from the reconstructed twin and manipulation task. It then repositions and reorients objects while maintaining stable support, sufficient space for robot manipulation, and task-relevant functional relationships. Each candidate scene is evaluated through rendering and task-relevant simulated interactions to verify visual plausibility, physical stability, and manipulation feasibility before acceptance.

#### 3.2.3 Physics Simulation and Rendering

The reconstructed assets are converted into physical models according to the interactions they must support. Rigid and articulated objects are simulated with PhysX [^41], using collision geometry and joint constraints to model contact and motion. For deformable objects, the harness supports physical representations suited to their behavior, including particle-based surfaces for cloth, rod-based models for ropes, and volumetric meshes for soft bodies. These representations are simulated using compatible PhysX or Newton [^10] solvers. Detailed visual surfaces are driven by the simulated deformation, enabling high-fidelity rendering without increasing the physical simulation resolution. For rendering, the harness combines interactive mesh assets and their surrounding environment within a shared USD scene. Using Omniverse RTX Renderer [^42], it supports both conventional mesh-based rendering and hybrid rendering that combines mesh objects with Gaussian-splat backgrounds.

#### 3.2.4 Physics Inference and Calibration

Beyond geometry and interaction structure, each simulation world requires physical parameters that govern object motion and contact, including mass, friction, damping, and material stiffness. The harness initializes these parameters from geometry and material estimates, for example, an object’s mass can be estimated from its volume and assumed density. The agent can further evaluate the initialized models through task-relevant simulation, checking their physical plausibility and ability to support intended interactions, such as stable contact, valid joint motion, and reasonable deformation. When simulations reveal unexpected behavior, the agent revises the relevant physical parameters or model configurations and repeats the affected checks.

When real-world interaction recordings are available, the harness further calibrates physical parameters against observed motion in simulation. The agent identifies parameters that can be constrained by the observed motion and designs corresponding simulation trials, specifying initial conditions, controls, and candidate parameter ranges to match the observed interactions. For each candidate, the harness resets the simulation, applies and verifies the effective parameter values, and records the resulting trajectories. These trajectories are then aligned with real-world observations to measure motion discrepancies, which guide subsequent parameter refinement.

### 3.3 Agent-Orchestrated Policy Development

Rather than following a fixed policy training pipeline, the agent adaptively orchestrates policy development based on task requirements and the demonstrations or policies already available. It selects suitable tools and learning methods to construct policies or refine existing ones. Throughout this process, feedback from simulated rollouts guides policy refinement and helps the agent determine whether additional demonstrations or further training are needed.

The agent can synthesize executable control programs in a *code-as-policy* paradigm [^36]. These programs can segment and localize task objects from visual observations, and then coordinate manipulation by combining BODex-style grasp optimization [^6] with motion planning through cuRobo [^47], or invoking model predictive control (MPC) [^39] to update actions using state feedback. It can also train state-based reinforcement learning (RL) policies with task-specific rewards constructed from task objectives and simulation states. Simulation feedback helps the agent revise program logic and tool parameters or refine RL reward designs. Both control programs and state-based RL policies can serve directly as task policies or generate demonstrations for subsequent learning.

The agent can train visuomotor policies such as ACT [^62] and Diffusion Policy [^9] using available or simulation-generated demonstrations. By collecting simulated demonstrations across diverse digital cousins with varied initial conditions, it broadens the range of task configurations represented in the training data. The agent evaluates these policies in simulation and uses observed failures to decide whether and how to refine them. When a compatible expert can provide corrective actions at states visited by the current policy, the agent can apply DAgger-style refinement [^45], adding these corrections to the demonstration set for further training. It can also train an RL decorator [^58] through simulated interactions, learning residual action corrections from task rewards while keeping the base policy frozen. Subsequent rollouts assess the updated policies and guide further development.

Across iterations, the agent distills validated development procedures into reusable skills, recording when they apply and which failures they address. These skills guide tool use and strategy selection on subsequent tasks. Finally, selected policies are evaluated on real robots.

## 4 Experiments

We organize our experiments around four key questions, moving from downstream robot learning to the underlying world-building process: (1) Can policies developed in the constructed simulation worlds successfully transfer to physical robots (Sec. 4.1)? (2) How do policy performance and generalization scale with interaction-data volume and world diversity (Sec. 4.2)? (3) How faithfully do the constructed worlds reproduce real-world appearance, geometry, and physical interactions (Sec. 4.3)? (4) Can the harness improve world-building on novel tasks by reusing accumulated experience (Sec. 4.4)?

### 4.1 Real-World Deployment

We first evaluate real-world performance on precision-demanding manipulation tasks. We conduct two complementary comparisons in Table 1, focusing on (a) the effectiveness of reconstructed simulation worlds for policy refinement and (b) the effectiveness of agentic policy development in simulation. All experiments are conducted on a physical Dexmate robot equipped with Sharpa dexterous hands and Orbbec RGB-D cameras. We report real-robot task success rates over 30 trials per task for each method.

##### Baselines.

We use two baseline groups to evaluate simulation world construction and agentic policy development.

*Simulation World Construction.* To isolate the effect of simulation environments, we adopt a common policy refinement setup. For each task, we first train an ACT policy [^62] on $60$ real-world demonstrations, as the shared initialization and imitation-learning baseline. Based on this policy, all methods use the same RL-decorator [^58] refinement procedure with equal amounts of data. We compare against (1) *Real-World Training*, which refines the policy using additional real-world interactions, (2) *PolaRiS* [^20] and (3) *SimFoundry* [^44], which construct interactive simulation environments from real-world observations. For a controlled comparison, all Real2Sim methods, including ours, use the same input videos and construct only digital twins.

*Agentic Policy Development.* With all methods using our simulation environments, we compare our agentic policy-development approach against (1) *ASPIRE* [^36] and (2) *ENPIRE* [^55], two agentic frameworks for automated robot policy development. All methods can utilize the provided $60$ real-world demonstrations within their respective strategies. We also include ACT trained on these demonstrations as the imitation-learning baseline.

Table 1: Real-world success rates on precision-demanding tasks.

(a) Comparison of Simulation-World Construction  
Method Peg Cup Gear Wipe Cap ACT (Imitation Learning) 66.7% 53.3% 43.3% 46.7% 53.3% Real-World Training 86.7% 96.7% 86.7% 60.0% 93.3% PolaRiS 83.3% 66.7% 60.0% 50.0% 63.3% SimFoundry 73.3% 83.3% 40.0% 46.7% 56.7% Real2Worlds2Real 100.0% 100.0% 93.3% 70.0% 93.3%

(b) Comparison of Agentic Policy Development  
Method Lift PickPlace Nut Cup ACT (Imitation Learning) 56.7% 50.0% 40.0% 53.3% ENPIRE 76.7% 83.3% 53.3% 80.0% ASPIRE 90.0% 86.7% 63.3% 80.0% Real2Worlds2Real 100.0% 90.0% 73.3% 100.0%

##### Tasks.

(1) Peg insertion (Peg): insert a peg into a hole. (2) Cup stacking (Cup): place a blue cup onto a white cup. (3) Gear insertion (Gear): insert a gear onto a board. (4) Tissue retrieval and wiping (Wipe): open a container, extract a tissue, and wipe the table. (5) Bottle-cap tightening (Cap): pick up a loose cap, place it on the bottle, and screw it tight. (6) Cup lifting (Lift): lift a light-blue cup at least 10 cm above its starting height. (7) Cup pick-and-place (PickPlace): pick up a blue cup and place it upright to the right of the white cup. (8) Nut tightening (Nut): tighten a nut on a fixed bolt by turning it five full rotations.

##### Results.

As shown in Table 1(a), Real2Worlds2Real substantially outperforms Real2Sim baselines and achieves comparable or better performance than Real-World Training on all tasks. The limited improvement of PolaRiS and SimFoundry over the ACT base policy underscores the importance of accurate task-critical geometry for policy refinement. For example, SimFoundry reconstructs the gears without teeth and with inaccurate shaft spacing, so corrections learned in simulation do not transfer to the real assembly, preventing effective refinement. Beyond reconstruction fidelity, simulation exposes the policy to a wider range of object placements under the same data budget, helping explain its gains over real-world refinement.

Table 1(b) shows Real2Worlds2Real outperforms agentic baselines, with notable gains on Nut and Cup. The Nut task illustrates our advantage: ASPIRE and ENPIRE rely on scripted turning motions sensitive to nut placement variations, whereas our framework augments scripted execution with a closed-loop policy to adjust actions based on execution feedback, improving robustness to such variations.

### 4.2 Scaling Interaction Data and World Diversity

Table 2: World quality on real scenes. Methods receive their prescribed inputs from the same captures. Completeness-aware quality scores penalize missing objects and false positives; surface F-score measures reference-visible surface accuracy and completeness. Bold marks the best results. Metric definitions and details are provided in the supplementary material.

<table><thead><tr><th rowspan="2">Method</th><th colspan="3">Visual Fidelity</th><th colspan="4">Geometric Fidelity</th><th colspan="2">Physical Fidelity</th><th colspan="2">Scene-level Fidelity</th></tr><tr><th>PSNR <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>SSIM <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>LPIPS <math><semantics><mo>↓</mo> <annotation>\downarrow</annotation></semantics></math></th><th>Depthquality <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Object F1 <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Positionquality <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Visible-surfaceF-score@1 cm <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Stability <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Penetrationquality <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Supportrecall <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th><th>Surface occupancyIoU <math><semantics><mo>↑</mo> <annotation>\uparrow</annotation></semantics></math></th></tr></thead><tbody><tr><th>ACDC</th><td>9.5</td><td>0.08</td><td>1.12</td><td>0.000</td><td>0.05</td><td>0.000</td><td>0.000</td><td>0.00</td><td>0.00</td><td>0.00</td><td>0.04</td></tr><tr><th>SimFoundry</th><td>10.4</td><td>0.60</td><td>0.66</td><td>0.005</td><td>0.26</td><td>0.006</td><td>0.002</td><td>0.17</td><td>0.00</td><td>0.01</td><td>0.05</td></tr><tr><th>PolaRiS</th><td>21.5</td><td>0.72</td><td>0.34</td><td>0.033</td><td>0.58</td><td>0.033</td><td>0.037</td><td>0.28</td><td>0.09</td><td>0.16</td><td>0.07</td></tr><tr><th>Ours w/o agent (fixed pipeline)</th><td>12.3</td><td>0.61</td><td>0.46</td><td>0.001</td><td>0.54</td><td>0.001</td><td>0.002</td><td>0.10</td><td>0.41</td><td>0.47</td><td>0.01</td></tr><tr><th>Ours w/o adaptive refinement</th><td>15.7</td><td>0.66</td><td>0.46</td><td>0.035</td><td>0.37</td><td>0.047</td><td>0.012</td><td>0.24</td><td>0.14</td><td>0.23</td><td>0.01</td></tr><tr><th>Ours</th><td>23.8</td><td>0.85</td><td>0.25</td><td>0.063</td><td>0.69</td><td>0.062</td><td>0.108</td><td>0.63</td><td>0.55</td><td>0.58</td><td>0.16</td></tr></tbody></table>

We investigate how Real2Worlds2Real’s simulation worlds support policy scaling with interaction-data volume and world diversity. To isolate these effects from agentic policy development, we adopt Diffusion Policy [^9] as a common policy learner under a fixed training setup. Using the representative Stack Cups task, we vary each dimension independently to assess policy performance and generalization.

Figure 4: Scaling interaction-data volume and world diversity on the representative Stack Cups task.

##### Interaction-Data Scaling.

As shown in Fig. 4(a), we vary the number of training demonstrations across a fixed set of simulation worlds, with randomized object initial poses. We evaluate the resulting policies on both seen and unseen scenes, observing that success rates initially improve but gradually plateau. We further enable DAgger-based refinement, where the agent collects corrective demonstrations from failed rollouts and incorporates them into subsequent training. This feedback-guided refinement yields additional performance gains beyond the plateau, highlighting the complementary benefits of increasing demonstration volume and learning from policy failures.

##### World-Diversity Scaling.

As shown in Fig. 4(b), we increase the number of training worlds from 10 to 1,000 via variations in object cousins, scene layouts, and backgrounds, while keeping the number of demonstrations fixed at 1,000. From the resulting policies on 100 unseen scenes, we observe consistent policy improvement as the number of training worlds increases, despite the fixed demonstration budget. The results reveal a clear scaling trend in policy generalization with increasing world diversity.

### 4.3 World Fidelity and Agentic Design

Table 3: Physics parameter estimation from a single RGB video. We evaluate parameter accuracy, motion prediction, and physical consistency; details are in the supplementary material.

<table><tbody><tr><th>Method</th><td>Param. Err. <math><semantics><mo>↓</mo> <annotation>\downarrow</annotation></semantics></math></td><td>Predict. Err. <math><semantics><mo>↓</mo> <annotation>\downarrow</annotation></semantics></math></td><td>Bound Viol. <math><semantics><mo>↓</mo> <annotation>\downarrow</annotation></semantics></math></td></tr><tr><th colspan="4">Default parameters</th></tr><tr><th>PhysX default</th><td>119.4%</td><td>83.1%</td><td>20.1%</td></tr><tr><th>LLM handbook values</th><td>25.0%</td><td>18.3%</td><td>20.1%</td></tr><tr><th colspan="4">Video-based system identification</th></tr><tr><th>NIRPI <sup><a href="#fn:17">17</a></sup></th><td>48.4%</td><td>17.1%</td><td>–</td></tr><tr><th>Garcia et al. <sup><a href="#fn:13">13</a></sup></th><td>3702%</td><td>515%</td><td>–</td></tr><tr><th colspan="4">Single-pass inference</th></tr><tr><th>2D tracking + analytic</th><td>24.4%</td><td>13.1%</td><td>–</td></tr><tr><th>Qwen3-VL-8B</th><td>48.2%</td><td>23.6%</td><td>33.9%</td></tr><tr><th>Claude Opus 5.5</th><td>25.4%</td><td>15.4%</td><td>20.0%</td></tr><tr><th>Ours</th><td>4.2%</td><td>2.6%</td><td>0.0%</td></tr></tbody></table>

##### World Quality.

Table 2 evaluates the visual, geometric, physical, and scene-level fidelity of reconstructed simulation worlds across real captures from Fruits [^44], HOPE-Video [^33] [^49], and ARKitScenes [^1]. Each method receives its prescribed input and is scored without post-hoc alignment or rescaling. Specifically, *visual fidelity* measures reference-view rendering quality (PSNR, SSIM, and LPIPS); *geometric fidelity* assesses depth accuracy, object detection completeness (Object F1), 3D placement accuracy (Position quality), and reference-visible surface reconstruction (Visible-surface F-score@1 cm); *physical fidelity* evaluates dynamic stability under gravity and collision-free placement in PyBullet (Stability and Penetration quality); and *scene-level fidelity* measures inter-object support relationships and spatial layout consistency (Support recall and Surface occupancy IoU). We further ablate the two core components: w/o agent replaces agentic orchestration with a fixed pipeline, and w/o adaptive refinement removes the feedback-driven refinement loop. Across all four dimensions, Real2Worlds2Real consistently outperforms Real2Sim baselines and our ablated variants, confirming that both agentic orchestration and adaptive refinement are essential for generating faithful worlds.

##### Physics Calibration.

We construct seven parameter-estimation tasks covering friction, restitution, and pendulum length from real videos in EV-RealPhys [^24], GAUGE [^52], and IRIS [^26]. Under a shared protocol, we compare default parameters, video-based system identification, 2D tracking with closed-form dynamics, and direct VLM inference. We assess agreement with reference values and motion prediction in held-out trials. As shown in Table 3, our method covers all seven tasks, achieving 4.2% parameter error and 2.6% prediction error. Its friction bounds satisfy observed motion constraints, and estimates vary little on the evaluated perturbation subset. Task coverage varies across methods; evaluation details are provided in the supplementary material.

Figure 5: Benefits of scaling the skill library. (a) Expanding the skill library reduces world-building token consumption from $28.1$ M to $13.9$ M while maintaining visual fidelity. (b) LIBERO-Pro Long success increases from 52.9% to 82.2%, with improvements under both position and task perturbations.

### 4.4 Self-Improvement through Skill Reuse

We test whether skills distilled from prior experience improve both ends of the Real2Sim2Real loop: building worlds and developing policies. In each experiment, we progressively expand the skill library while keeping the inputs, evaluation criteria, and other settings fixed.

##### World-building efficiency.

We test whether experience from other tasks transfers to a new one, using lemon cutting as a held-out task. The agent builds the lemon-cutting world under four nested skill libraries: starting from the base skills, each extends the previous one with skills distilled from related tasks, namely fruit-handling experience, a geometric-cutting skill, and a full interactive-cutting skill. Inputs and verification criteria are identical across runs. As shown in Fig. 5(a), the tokens needed to pass verification fall at every level, from 28.1M to 13.9M (about 50%), while reconstruction quality remains comparable (SSIM of 0.925 vs. 0.929), indicating that the agent reuses stored procedures instead of rediscovering them by trial and error.

##### Long-horizon task success.

On LIBERO-Pro Long [^63], the agent writes control scripts for 20 long-horizon tasks, half with position and half with task perturbations, each evaluated on 50 held-out initial states. As the library grows from 0 to 136 skills acquired on other tasks, overall success rises from 52.9% to 82.2% (Fig. 5(b)), with gains under both position (46.8% to 78.8%) and task perturbations (59.0% to 85.6%). Even the mean over all candidate programs, without selecting the best, rises from 44.1% to 69.1%, showing that the skills yield better programs rather than better picks. In contrast, prior methods without a skill library ($\pi_{0.5}$ [^19], CaP-Agent0 [^12]) stay at or below 8%.

## 5 Conclusion

We presented Real2Worlds2Real, a self-improving agentic framework for scaling Real2Sim2Real. From limited real-world observations, its harness constructs faithful digital twins and diverse, physically executable digital cousins, supporting adaptive data generation and policy development. Visual and execution feedback guide world and policy refinement, while successful procedures are distilled into reusable skills for future tasks. Experiments demonstrate improved world fidelity and effective policy transfer to real robots, alongside performance and generalization gains from increasing interaction data and world diversity. Accumulated skills further improve world-building efficiency and long-horizon task success, highlighting the value of experience reuse across the pipeline.

## LLM Usage Statement

We used GPT-6 Astra within the proposed tool-orchestration framework for simulation-world construction and simulation-driven policy development. Qwen3-VL-8B and Claude were used as comparison models in the video-based physical-parameter estimation experiments.

ChatGPT was used to assist with language polishing and LaTeX table formatting. All scientific claims, experimental results, and final manuscript content were verified by the authors, who take full responsibility for this work.

[^1]: G. Baruch, Z. Chen, A. Dehghan, T. Dimry, Y. Feigin, P. Fu, T. Gebauer, B. Joffe, D. Kurz, A. Schwartz, et al. (2021) Arkitscenes: a diverse real-world dataset for 3d indoor scene understanding using mobile rgb-d data. arXiv preprint arXiv:2111.08897. Cited by: §4.3.

[^2]: J. Bjorck, F. Castañeda, N. Cherniadev, X. Da, R. Ding, L. Fan, Y. Fang, D. Fox, F. Hu, S. Huang, et al. (2025) Gr00t n1: an open foundation model for generalist humanoid robots. arXiv preprint arXiv:2503.14734. Cited by: §1.

[^3]: K. Black, N. Brown, D. Driess, A. Esmail, M. Equi, C. Finn, N. Fusai, L. Groom, K. Hausman, B. Ichter, et al. (2024) $\pi_{0}$: a vision-language-action flow model for general robot control. arXiv preprint arXiv:2410.24164. Cited by: §1.

[^4]: J. Cen, C. Yu, H. Yuan, Y. Jiang, S. Huang, J. Guo, X. Li, Y. Song, H. Luo, F. Wang, et al. (2025) Worldvla: towards autoregressive action world model. arXiv preprint arXiv:2506.21539. Cited by: §1.

[^5]: G. Chen, Q. Xia, J. Peng, H. Zhang, P. Jing, B. Ma, J. Qian, Y. Cheng, Z. Jiao, B. Zhou, et al. (2026) Agentic real2sim: physics-based world modeling with vision-language agents. arXiv preprint arXiv:2607.19190. Cited by: §1, §2.1.

[^6]: J. Chen, Y. Ke, and H. Wang (2025) Bodex: scalable and efficient robotic dexterous grasp synthesis using bilevel optimization. In 2025 IEEE International Conference on Robotics and Automation (ICRA), pp. 01–08. Cited by: §3.3.

[^7]: X. Chen, F. Chu, P. Gleize, K. J. Liang, A. Sax, H. Tang, W. Wang, M. Guo, T. Hardin, X. Li, et al. (2026) Sam 3d: 3dfy anything in images. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 7220–7232. Cited by: §2.1.

[^8]: Z. Chen, A. Walsman, M. Memmel, K. Mo, A. Fang, K. Vemuri, A. Wu, D. Fox, and A. Gupta (2024) Urdformer: a pipeline for constructing articulated simulation environments from real-world images. arXiv preprint arXiv:2405.11656. Cited by: §2.1.

[^9]: C. Chi, Z. Xu, S. Feng, E. Cousineau, Y. Du, B. Burchfiel, R. Tedrake, and S. Song (2025) Diffusion policy: visuomotor policy learning via action diffusion. The International Journal of Robotics Research 44 (10-11), pp. 1684–1704. Cited by: §3.3, §4.2.

[^10]: N. Contributors (2025) Newton: gpu-accelerated physics simulation for robotics, and simulation research. Newton a Series of LF Projects, LLC. Cited by: §3.2.3.

[^11]: T. Dai, J. Wong, Y. Jiang, C. Wang, C. Gokmen, R. Zhang, J. Wu, and L. Fei-Fei (2024) Automated creation of digital cousins for robust policy learning. arXiv preprint arXiv:2410.07408. Cited by: §1, §2.1.

[^12]: L. Fu, J. Yu, K. El-Refai, E. Kou, H. Xue, H. Huang, W. Xiao, G. Wang, D. Niu, F. Li, et al. (2026) CaP-x: a framework for benchmarking and improving coding agents for robot manipulation. arXiv preprint arXiv:2603.22435. Cited by: §4.4.

[^13]: A. C. Garcia, J. Warchocki, J. Van Gemert, D. Brinks, and N. Tomen (2025) Learning physics from video: unsupervised physical parameter estimation for continuous dynamical systems. In Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, pp. 27924–27933. Cited by: Table 3.

[^14]: C. Garrett, A. Mandlekar, B. Wen, and D. Fox (2024) Skillmimicgen: automated demonstration generation for efficient skill learning and deployment. arXiv preprint arXiv:2410.18907. Cited by: §2.2.

[^15]: R. Gong, X. Zhang, J. Shang, M. V. Minniti, J. Patel, V. Pepe, R. Yan, A. Gundogdu, I. Kapelyukh, A. Abbas, et al. (2025) Anytask: an automated task and data generation framework for advancing sim-to-real policy learning. arXiv preprint arXiv:2512.17853. Cited by: §2.2.

[^16]: X. Han, J. Yu, M. Liu, Y. Chen, X. Lyu, Y. Tian, B. Wang, W. Zhang, and J. Pang (2026) Re 3 sim: generating high-fidelity simulation data via 3d-photorealistic real-to-sim for robotic manipulation. In 2026 IEEE International Conference on Robotics and Automation (ICRA), pp. 20781–20788. Cited by: §1, §2.1.

[^17]: F. Hofherr, L. Koestler, F. Bernard, and D. Cremers (2023) Neural implicit representations for physical parameter inference from a single video. In 2023 IEEE/CVF Winter Conference on Applications of Computer Vision (WACV), pp. 2092–2102. Cited by: Table 3.

[^18]: P. Hua, M. Liu, A. Macaluso, Y. Lin, W. Zhang, H. Xu, and L. Wang (2024) Gensim2: scaling robot data generation with multi-modal and reasoning llms. arXiv preprint arXiv:2410.03645. Cited by: §2.2.

[^19]: P. Intelligence, K. Black, N. Brown, J. Darpinian, K. Dhabalia, D. Driess, A. Esmail, M. Equi, C. Finn, N. Fusai, et al. (2025) $\pi_{0.5}$: a vision-language-action model with open-world generalization. arXiv preprint arXiv:2504.16054. Cited by: §4.4.

[^20]: A. Jain, M. Zhang, K. Arora, W. Chen, M. Torne, M. Z. Irshad, S. Zakharov, Y. Wang, S. Levine, C. Finn, et al. (2025) Polaris: scalable real-to-sim evaluations for generalist robot policies. arXiv preprint arXiv:2512.16881. Cited by: §1, §2.1, §4.1.

[^21]: G. Jiang, H. Chang, R. Qiu, Y. Liang, M. Ji, J. Zhu, Z. Dong, X. Zou, and X. Wang (2026) GSWorld: closed-loop photorealistic simulation suite for robot manipulation. In 2026 IEEE International Conference on Robotics and Automation (ICRA), pp. 384–391. External Links: [Document](https://dx.doi.org/10.1109/ICRA57385.2026.11697084) Cited by: §1, §2.1.

[^22]: H. Jiang, H. Hsu, K. Zhang, H. Yu, S. Wang, and Y. Li (2025) Phystwin: physics-informed reconstruction and simulation of deformable objects from videos. In 2025 IEEE/CVF International Conference on Computer Vision (ICCV), pp. 7219–7230. Cited by: §1, §2.1.

[^23]: Z. Jiang, Y. Xie, K. Lin, Z. Xu, W. Wan, A. Mandlekar, L. J. Fan, and Y. Zhu (2025) Dexmimicgen: automated data generation for bimanual dexterous manipulation via imitation learning. In 2025 IEEE International Conference on Robotics and Automation (ICRA), pp. 16923–16930. Cited by: §2.2.

[^24]: R. K. Kandukuri, M. Strecke, and J. Stueckler (2024) Physics-based rigid body object tracking and friction filtering from rgb-d videos. In 2024 International Conference on 3D Vision (3DV), pp. 1259–1269. Cited by: §4.3.

[^25]: B. Kerbl, G. Kopanas, T. Leimkühler, G. Drettakis, et al. (2023) 3d gaussian splatting for real-time radiance field rendering.. ACM Trans. Graph. 42 (4), pp. 139–1. Cited by: §3.2.1.

[^26]: R. Khanbayov, M. R. Barhdadi, E. Serpedin, and H. Kurban (2026) Iris: a real-world benchmark for inverse recovery and identification of physical dynamic systems from monocular video. In European Conference on Computer Vision, pp. 366–383. Cited by: §4.3.

[^27]: M. J. Kim, Y. Gao, T. Lin, Y. Lin, Y. Ge, G. Lam, P. Liang, S. Song, M. Liu, C. Finn, et al. (2026) Cosmos policy: fine-tuning video models for visuomotor control and planning. arXiv preprint arXiv:2601.16163. Cited by: §1.

[^28]: M. J. Kim, K. Pertsch, S. Karamcheti, T. Xiao, A. Balakrishna, S. Nair, R. Rafailov, E. Foster, G. Lam, P. Sanketi, et al. (2024) Openvla: an open-source vision-language-action model. arXiv preprint arXiv:2406.09246. Cited by: §1.

[^29]: L. Le, J. Xie, W. Liang, H. Wang, Y. Yang, Y. J. Ma, K. Vedder, A. Krishna, D. Jayaraman, and E. Eaton (2025) Articulate-anything: automatic modeling of articulated objects via a vision-language foundation model. In International Conference on Learning Representations, Vol. 2025, pp. 17578–17602. Cited by: §2.1.

[^30]: B. Li, Y. Zhang, and C. Liu (2026) ARSTAG: an agentic real2sim2real system for task-specific robot data generation. arXiv preprint arXiv:2609.24563. Cited by: §2.1, §2.2.

[^31]: Z. Li, Y. Yang, S. Xie, K. Xu, T. Chen, Y. Wang, Z. Shen, Y. Shen, Y. Chen, W. Li, et al. (2026) Lehome: a simulation environment for deformable object manipulation in household scenarios. arXiv preprint arXiv:2604.22363. Cited by: §3.2.2.

[^32]: K. Lin, V. Ragunath, A. McAlinden, A. Prasad, J. Wu, Y. Zhu, and J. Bohg (2025) Constraint-preserving data generation for one-shot visuomotor policy generalization. In 9th Annual Conference on Robot Learning, Cited by: §2.2.

[^33]: Y. Lin, J. Tremblay, S. Tyree, P. A. Vela, and S. Birchfield (2021) Multi-view fusion for multi-level robotic scene understanding. In 2021 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), pp. 6817–6824. Cited by: §4.3.

[^34]: H. Lu, R. Wu, Y. Li, S. Li, Z. Zhu, C. Ning, Y. Shen, L. Luo, Y. Chen, and H. Dong (2024) Garmentlab: a unified simulation and benchmark for garment manipulation. Advances in Neural Information Processing Systems 37, pp. 11866–11903. Cited by: §3.2.2.

[^35]: J. Lu, Z. Shen, Y. Wang, S. Liu, S. Xu, S. Xie, J. Xu, F. Jiang, J. Yang, C. Xie, et al. (2026) From seeing to simulating: generative high-fidelity simulation with digital cousins for generalizable robot learning and evaluation. arXiv preprint arXiv:2604.15805. Cited by: §1, §2.1.

[^36]: R. Lu, Y. Wu, E. Kou, L. Fu, W. Xiao, A. Mandlekar, Y. Xu, G. Shi, K. Goldberg, A. Chen, et al. (2026) ASPIRE: agentic/skills discovery for robotics. arXiv preprint arXiv:2607.00272. Cited by: §3.3, §4.1.

[^37]: Y. J. Ma, W. Liang, G. Wang, D. Huang, O. Bastani, D. Jayaraman, Y. Zhu, J. Fan, et al. (2024) Eureka: human-level reward design via coding large language models. In International conference on learning Representations, Vol. 2024, pp. 26516–26560. Cited by: §2.1.

[^38]: A. Mandlekar, S. Nasiriany, B. Wen, I. Akinola, Y. Narang, L. Fan, Y. Zhu, and D. Fox (2023) Mimicgen: a data generation system for scalable robot learning using human demonstrations. arXiv preprint arXiv:2310.17596. Cited by: §2.2.

[^39]: D. Q. Mayne, J. B. Rawlings, C. V. Rao, and P. O. Scokaert (2000) Constrained model predictive control: stability and optimality. Automatica 36 (6), pp. 789–814. Cited by: §3.3.

[^40]: A. Novikov, N. Vũ, M. Eisenberger, E. Dupont, P. Huang, A. Z. Wagner, S. Shirobokov, B. Kozlovskii, F. J. Ruiz, A. Mehrabian, et al. (2025) Alphaevolve: a coding agent for scientific and algorithmic discovery. arXiv preprint arXiv:2506.13131. Cited by: §2.1.

[^41]: NVIDIA (n.d) NVIDIA PhysX SDK. Note: SoftwareAccessed November 15, 2026 External Links: [Link](https://github.com/NVIDIA-Omniverse/PhysX) Cited by: §3.2.3.

[^42]: NVIDIA (n.d) Omniverse RTX Renderer. Note: Software documentationAccessed November 15, 2026 External Links: [Link](https://docs.omniverse.nvidia.com/materials-and-rendering/latest/rtx-renderer_overview.html) Cited by: §3.2.3.

[^43]: M. N. Qureshi, S. Garg, F. Yandun, D. Held, G. Kantor, and A. Silwal (2025) Splatsim: zero-shot sim2real transfer of rgb manipulation policies using gaussian splatting. In 2025 IEEE International Conference on Robotics and Automation (ICRA), pp. 6502–6509. Cited by: §2.1.

[^44]: N. Ranawaka, J. Wong, W. Pai, W. Chu, T. Dai, M. Moghani, H. Yin, Y. Jiang, W. Durbano, B. Huynh, et al. (2026) Simfoundry: modular and automated scene generation for policy learning and evaluation. arXiv preprint arXiv:2606.28276. Cited by: §1, §2.1, §4.1, §4.3.

[^45]: S. Ross, G. Gordon, and D. Bagnell (2011) A reduction of imitation learning and structured prediction to no-regret online learning. In Proceedings of the fourteenth international conference on artificial intelligence and statistics, pp. 627–635. Cited by: §3.3.

[^46]: M. Sato, T. Matsushima, Y. Matsuo, and Y. Iwasawa (2026) Dream: deployment-time demonstration generation via real-to-sim for scalable policy adaptation. arXiv preprint arXiv:2608.29078. Cited by: §2.2.

[^47]: B. Sundaralingam, S. K. S. Hari, A. Fishman, C. Garrett, K. Van Wyk, V. Blukis, A. Millane, H. Oleynikova, A. Handa, F. Ramos, et al. (2023) Curobo: parallelized collision-free minimum-jerk robot motion generation. arXiv preprint arXiv:2310.17274. Cited by: §3.3.

[^48]: M. Torne, A. Simeonov, Z. Li, A. Chan, T. Chen, A. Gupta, and P. Agrawal (2024) Reconciling reality through simulation: a real-to-sim-to-real approach for robust manipulation. arXiv preprint arXiv:2403.03949. Cited by: §1, §2.1.

[^49]: S. Tyree, J. Tremblay, T. To, J. Cheng, T. Mosier, J. Smith, and S. Birchfield (2022) 6-dof pose estimation of household objects for robotic manipulation: an accessible dataset and benchmark. In 2022 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), pp. 13081–13088. Cited by: §4.3.

[^50]: G. Wang, Y. Xie, Y. Jiang, A. Mandlekar, C. Xiao, Y. Zhu, L. Fan, and A. Anandkumar (2023) Voyager: an open-ended embodied agent with large language models. arXiv preprint arXiv:2305.16291. Cited by: §2.1.

[^51]: J. Wang, Y. Qin, K. Kuang, Y. Korkmaz, A. Gurumoorthy, H. Su, and X. Wang (2024) Cyberdemo: augmenting simulated human demonstration for real-world dexterous manipulation. In 2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 17952–17963. Cited by: §2.2.

[^52]: S. Wang, Y. Feng, X. Jiang, S. Tian, N. Yan, X. Shen, C. Lyu, H. Wang, Y. Zhou, H. Wang, et al. (2026) Gauge: a measurement-grounded benchmark for physical fidelity in simulation engines and video world models. arXiv preprint arXiv:2608.05948. Cited by: §4.3.

[^53]: Y. Wang, Y. Li, L. Fei-Fei, J. Wu, and H. Huang (2026) DexAgent: an agentic human2sim2robot framework for dexterous manipulation with self-evolving tool library. arXiv preprint arXiv:2609.35318. Cited by: §2.2.

[^54]: Y. Wang, Z. Xian, F. Chen, T. Wang, Y. Wang, K. Fragkiadaki, Z. Erickson, D. Held, and C. Gan (2023) Robogen: towards unleashing infinite data for automated robot learning via generative simulation. arXiv preprint arXiv:2311.01455. Cited by: §2.1, §2.2.

[^55]: W. Xiao, J. Xie, T. Zhang, H. Lin, L. Fu, H. Xue, J. Lu, Y. Yang, C. Dai, Z. Wang, et al. (2026) ENPIRE: agentic robot policy self-improvement in the real world. arXiv preprint arXiv:2606.19980. Cited by: §4.1.

[^56]: Y. Yang, F. Sun, L. Weihs, E. VanderBilt, A. Herrasti, W. Han, J. Wu, N. Haber, R. Krishna, L. Liu, et al. (2024) Holodeck: language guided generation of 3d embodied ai environments. In 2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), pp. 16277–16287. Cited by: §2.1.

[^57]: S. Ye, Y. Ge, K. Zheng, S. Gao, S. Yu, G. Kurian, S. Indupuru, Y. L. Tan, C. Zhu, J. Xiang, et al. (2026) World action models are zero-shot policies. arXiv preprint arXiv:2602.15922. Cited by: §1.

[^58]: X. Yuan, T. Mu, S. Tao, Y. Fang, Z. Zhang, and H. Su (2025) Policy decorator: model-agnostic online refinement for large policy model. In International Conference on Learning Representations, Vol. 2025, pp. 28129–28164. Cited by: §3.3, §4.1.

[^59]: E. Zelikman, E. Lorch, L. Mackey, and A. T. Kalai (2023) Self-taught optimizer (stop): recursively self-improving code generation. arXiv preprint arXiv:2310.02304. Cited by: §2.1.

[^60]: J. Zhang, S. Hu, C. Lu, R. Lange, and J. Clune (2026) Darwin gödel machine: open-ended evolution of self-improving agents. In International Conference on Learning Representations, Vol. 2026, pp. 104223–104294. Cited by: §2.1.

[^61]: K. Zhang, S. Sha, H. Jiang, M. Loper, H. Song, G. Cai, Z. Xu, X. Hu, C. Zheng, and Y. Li (2026) Real-to-sim robot policy evaluation with gaussian splatting simulation of soft-body interactions. In 2026 IEEE International Conference on Robotics and Automation (ICRA), pp. 22356–22363. Cited by: §2.1.

[^62]: T. Z. Zhao, V. Kumar, S. Levine, and C. Finn (2023) Learning fine-grained bimanual manipulation with low-cost hardware. arXiv preprint arXiv:2304.13705. Cited by: §3.3, §4.1.

[^63]: X. Zhou, Y. Xu, G. Tie, Y. Chen, G. Zhang, D. Chu, P. Zhou, and L. Sun (2025) LIBERO-PRO: towards robust and fair evaluation of Vision-Language-Action models beyond memorization. arXiv preprint arXiv:2510.03827. Cited by: §4.4.

[^64]: H. Zhu, L. Zhao, K. M. Cheng, S. Li, and K. Fragkiadaki (2026) SkillWeaver: agentic exploration over neural interaction skills for scalable robot data generation. arXiv preprint arXiv:2609.36171. Cited by: §2.2.
