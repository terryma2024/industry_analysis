---
source_id: "SRC-robotics-831"
title: "UniLab A Heterogeneous Architecture for Robot RL"
source_type: "research_project"
publisher: "Jia et al. / UniLab"
source_date: "2026"
url: "https://unilabsim.github.io/paper/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-831
---
# UniLab A Heterogeneous Architecture for Robot RL

## UniLab: A Heterogeneous Architecture for Robot RL Beyond GPU-Dominant Paradigms

🎉 Accepted at **CoRL 2026**

Yufei Jia <sup>1*</sup>, Zhanxiang Cao <sup>2,3*</sup>, Mingrui Yu <sup>1*</sup>, Heng Zhang <sup>4*</sup>, Shenyu Chen <sup>5*</sup>, Dixuan Jiang <sup>6*</sup>, Meng Li [^7], Xiaofan Li <sup>7</sup>, Yiyang Liu [^1], Junzhe Wu <sup>1</sup>, Zheng Li [^11], XiLin Fang [^8], Ting-Yu Tsui <sup>1</sup>, Shengcheng Fu <sup>9,3</sup>, Haoyang Li <sup>2,3</sup>, Anqi Wang [^10], Zifan Wang <sup>11</sup>, Dongjie Zhu <sup>1</sup>, Chenyu Cao [^12], Zhenbiao Huang [^13], Ziang Zheng <sup>1</sup>, Jie Lu [^14], Xin Ma [^15], Zhengyang Wei <sup>15</sup>, Xiang Zhao [^4], Tianyue Zhan <sup>2,3</sup>, Ye He [^16], Yuxiang Chen [^17], Yizhou Jiang <sup>1</sup>, Yue Li <sup>10</sup>, Haizhou Ge <sup>1</sup>, Yuhang Dong [^18], Fan Jia [^19], Ziheng Zhang <sup>19</sup>, Meng Zhang <sup>19</sup>, Xiwa Deng <sup>4</sup>, Zhixing Chen <sup>1</sup>, Hanyang Shao <sup>10</sup>, Chenxin Dong <sup>19</sup>, Yixuan Li [^6], Yizhi Chen <sup>9,3</sup>, Bokui Chen <sup>1</sup>, Kaifeng Zhang [^20], Hanqing Cui <sup>4</sup>, Yusen Qin [^21], Ruqi Huang <sup>1</sup>, Lei Han <sup>10†</sup>, Tiancai Wang <sup>19†</sup>, Xiang Li <sup>1†</sup>, Yue Gao <sup>2,3†</sup>, Guyue Zhou <sup>1†</sup>

<sup>1</sup> THU, [^2] SJTU, [^3] SII, <sup>4</sup> Motphys, [^5] HITSZ, <sup>6</sup> BIT, <sup>7</sup> NEU, <sup>8</sup> SUSTech, [^9] TJU, <sup>10</sup> DISCOVER Robotics, <sup>11</sup> HKUST(GZ), <sup>12</sup> Galbot, <sup>13</sup> NUS, <sup>14</sup> WTU, <sup>15</sup> HBUT, <sup>16</sup> AMD, <sup>17</sup> NJU, <sup>18</sup> ZJU, <sup>19</sup> Dexmal, <sup>20</sup> Sharpa, <sup>21</sup> D-Robotics

\* Core contributors. † Advising. Correspondence: Yufei Jia <jyf23@mails.tsinghua.edu.cn>

**Keywords:** Robot Reinforcement Learning, Systems, Heterogeneous Training

![UniLab teaser: representative robot-control tasks](https://unilabsim.github.io/paper/assets/figures/teaser.png)

Figure 1: Representative robot-control tasks in UniLab; "Uni" means unified cross-platform training. Teaser image rendered with MotrixSim.

## Abstract

Simulation-based RL for contemporary robot control is increasingly organized around GPU-resident simulation: physics, rollout collection, and learning are placed on a single GPU-centric execution path. This paradigm has greatly improved training speed, but it has also encouraged a default assumption that efficient training requires physics to reside on the GPU. We revisit this assumption. Our view is that, in simulation-dominated robot control, the essential question is not which processor runs physics, but whether simulation throughput, policy learning, and runtime synchronization form an efficient end-to-end loop.

We present **UniLab**, a heterogeneous CPU-simulation / GPU-learning architecture that decouples CPU-parallel simulation from GPU policy updates through a unified runtime for data movement, buffering, and synchronization. UniLab is implemented as a complete and extensible training system using MuJoCoUni and MotrixSim CPU-batched physics backends, supporting PPO, FastSAC, FlashSAC, and APPO. On representative simulation-based robot control tasks, UniLab improves end-to-end training efficiency by $3\text{--}10\times$ under the same hardware configuration, while reducing dependence on the NVIDIA CUDA-based software stack and supporting cross-platform execution on the Apple macOS platform and the AMD ROCm and Intel XPU accelerator backends.

These results show that GPU simulation is an effective path to efficient training, but not a necessary one, broadening the practical system choices available for robot RL training. Project page: [https://unilabsim.github.io](https://unilabsim.github.io/).

## 1\. Introduction

Training infrastructure has become a first-order factor in simulation-based robot RL: faster training reduces the wall-clock cost of a single experiment, shortens system and algorithm iteration cycles, and expands the range of tasks that can be studied under practical hardware budgets. The dominant answer in recent years has been clear: place physics simulation, rollout collection, and learning on a GPU-centric execution path; Isaac Gym, Isaac Lab, MuJoCo Playground, mjlab, ManiSkill3, and Genesis show that large-scale GPU-resident environment parallelism can greatly accelerate robot control training. This success has shaped the current community default that efficient training should be organized around GPU-resident physics, tying high-throughput experimentation to a narrower set of GPU-resident software environments.

Robot RL training, however, is a closed-loop system coupling data generation, policy updates, and synchronization constraints, not a simulator benchmark alone. In simulation-dominated tasks, end-to-end efficiency depends on simulation throughput, learner utilization, collector–learner synchronization, data movement and buffering overhead, and whether hardware is allocated to the stage that actually limits wall-clock time: the learner may wait for rollouts, collectors may wait for new parameters, and data movement or buffering may erase parallel gains. Whether physics runs on the GPU is therefore one design choice within a broader systems organization problem.

High-throughput environment execution is also possible outside GPU-resident physics. General RL systems have long used CPU-side vectorized or batched environments, and robot RL has precedents for CPU-distributed or CPU-parallel simulation, including OpenAI's Rubik's-cube hand system and recent RaiSim-based locomotion work. Algorithmic data dependencies further shape this organization: PPO preserves the strongest rollout/update synchronization constraint; APPO allows collection and learning to overlap while remaining close to the on-policy setting; and off-policy methods such as FastSAC and FlashSAC further relax the dependence of each update on trajectories from the latest policy. This ordering lets us study algorithms as synchronization regimes: PPO tests whether CPU simulation can sustain strictly synchronized training, APPO tests collector–learner overlap once synchronization is relaxed, and FastSAC/FlashSAC test the replay-based producer–consumer path. This motivates the systems question studied here: can CPU-side batched rigid-body simulation, GPU-side policy learning, and the runtime path between them form an efficient end-to-end training loop?

This paper asks whether efficient simulation-based robot control training must rely on GPU-resident simulation. Our thesis is that simulation-dominated robot control training requires high-throughput, well-coordinated simulation-learning execution, rather than GPU-resident simulation itself. We focus on representative robot control tasks in simulation, leaving real-world RL and vision-dominated settings outside the scope of this paper.

We present **UniLab**, a heterogeneous CPU-simulation / GPU-learning training architecture. CPU-side MuJoCoUni and MotrixSim backends perform batched rigid-body simulation and data generation, GPU resources perform policy and value learning, and a unified runtime coordinates data movement, buffering, and synchronization. UniLab is a training-system organization rather than a new policy optimization algorithm; it is implemented as a complete and extensible training system with unified training and evaluation entrypoints and explicit task/backend interfaces, while supporting PPO, FastSAC, FlashSAC, and APPO in one framework.

Across representative simulated robot-control benchmarks, UniLab improves end-to-end training efficiency by $3\text{--}10\times$ on the same single-GPU/single-CPU workstation, while reducing dependence on the NVIDIA CUDA-based software stack and supporting execution on Apple macOS, AMD ROCm, and Intel XPU backends. Our contributions are threefold:

- **Systems framing.** We recast efficient robot RL training as a systems organization problem for the simulation-learning closed loop, rather than a consequence of GPU-resident physics alone.
- **Heterogeneous training architecture.** We present UniLab, which connects CPU-batched physics backends, a GPU learner, data buffering, and parameter synchronization through a unified runtime, while supporting PPO, FastSAC, FlashSAC, and APPO in one framework.
- **End-to-end evidence.** We show $3\text{--}10\times$ wall-clock gains across robot embodiments, control workloads, and practical algorithms, together with execution evidence on macOS, ROCm, and XPU backends.

## 2\. Related Work

### 2.1 GPU-Resident Robot Learning

| System | Physics | Batch | Coupling |
| --- | --- | --- | --- |
| `IsaacGym` | PhysX | GPU-C | GPU-sync |
| `IsaacLab` | PhysX | GPU-C | GPU-sync |
| `Genesis` | Taichi | GPU-C/M/R | GPU-sync |
| `MJP` | MJX | GPU-C | GPU-sync |
| `MjLab` | MJWarp | GPU-C | GPU-sync |
| **UniLab** | MJU/Mtx | CPU | H-async/sync |

*Note.* GPU-C/M/R: GPU batched physics on CUDA/Metal/ROCm. GPU-sync: synchronized GPU simulation–learning; H-async/sync: CPU simulation with GPU learning. MJU/Mtx/MJP: MuJoCoUni/MotrixSim/MuJoCo\_playground.

The dominant systems path for efficient robot RL training has been to place physics simulation, rollout collection, and learning on a GPU-centric execution path. MuJoCo provides a widely used foundation for robot control simulation, while Isaac Gym, Isaac Lab, MuJoCo Playground, mjlab, ManiSkill3, and Genesis have made large-scale GPU-resident environment parallelism a standard practice for robot learning.

### 2.2 Systems Lesson from GPU Simulation

The central lesson from GPU-resident systems is the integration of fast physics execution with tightly coupled rollout collection and learner updates. For on-policy methods such as PPO, this organization fits synchronized batched rollout/update cycles and has proven effective across robot-control workloads. We adopt this systems lesson but separate the training-system principle from one hardware path: efficient training requires low-overhead data generation, learning, and synchronization, while GPU kernels are most effective for regular, dense, and statically shaped execution; dynamic active contact sets, sparse interactions, collision handling, contact solving, closed-chain or other constraint handling, and contact-rich manipulation all stress this execution model.

### 2.3 CPU-Parallel Environment Execution

High-throughput environment execution also has a history outside GPU-resident physics. In general RL, EnvPool, RLlib, Tianshou, and PufferLib use CPU-side vectorized, batched, or parallel rollout collection as core system components. Robot RL also has CPU-distributed or CPU-parallel precedents, including OpenAI's Rubik's-cube hand system and recent RaiSim-based locomotion work. These examples show that CPU-side environment parallelism is viable; UniLab asks whether, under the same hardware setting, modern CPU-batched simulation and a GPU learner can form an efficient end-to-end training path through a low-overhead runtime rather than only at extreme worker-cluster scale.

### 2.4 Replay-Based Robot-Control Acceleration

Algorithmic data dependencies further shape the system organization. PPO is the practical default in many large-scale robot-training workloads, but its on-policy updates preserve strong synchronization between rollout generation and learner updates. Replay-based methods such as SAC and TD3 can reuse past experience and relax this dependence, while FastTD3, FastSAC, and FlashSAC show that this direction can accelerate high-dimensional robot control. UniLab studies the complementary systems question: when data dependencies are relaxed, how can CPU simulation and GPU learning be coordinated to improve end-to-end wall-clock efficiency?

## 3\. UniLab Architecture

This section describes UniLab as an end-to-end training loop that combines CPU-side batched rigid-body simulation, GPU-side policy and value learning, and a unified runtime for coordinating the data path between them.

![UniLab system architecture](https://unilabsim.github.io/paper/assets/figures/UniLab-System-Architecture.png)

Figure 2: UniLab system architecture. The figure shows the data, scheduling, and parameter-synchronization paths between CPU-side batched physics backends, the unified runtime, and the GPU learner.

### 3.1 Design Objective and Requirements

The design objective is to improve the efficiency of the full simulation-learning loop without requiring GPU-resident simulation. UniLab follows hardware roles: CPUs generate large-scale simulation data, GPUs perform dense learning updates, and the runtime minimizes coordination cost. This objective induces three requirements:

**CPU-side simulation throughput.** CPU-side batched rigid-body simulation must sustain enough throughput to continuously generate data for the workloads studied here.

**Non-blocking GPU learning.** The GPU learner should consume buffered experience rather than idling behind rollout generation.

**Controlled runtime overhead.** Data movement, buffering, and parameter synchronization must remain low-overhead so that the heterogeneous split does not degenerate into blocking handoffs.

### 3.2 Execution Architecture

The system organization consists of: **CPU workers** that generate trajectories or transitions, a **GPU learner** that performs policy and value updates, and a **unified runtime** that coordinates data movement, buffering, scheduling, and parameter synchronization.

**Collection–update timing and overlap.** UniLab supports both synchronized and loosely coupled collection–update timing. Standard PPO uses a synchronized rollout/update cycle. APPO follows an asynchronous on-policy formulation: the collector writes fixed-horizon rollouts into a shared ring buffer while continuing on the CPU; the learner drains available rollouts and performs V-trace correction and PPO-style updates on the GPU. CPU collection and GPU learning therefore overlap in wall-clock time. FastSAC and FlashSAC use replay-based timing: collectors insert transition batches into a shared replay buffer, while the learner performs multiple updates from device batches.

![Collection-update timing and overlap](https://unilabsim.github.io/paper/assets/figures/One-Cycle_Pipeline_Timeline.png)

Figure 3: Collection–update timing and overlap.

**Runtime abstraction.** The unified runtime lets synchronized and loosely coupled execution share one system stack, connecting robot assets, task configurations, simulation backends, and learning algorithms through explicit interfaces.

### 3.3 CPU Physics Backends and Task Interface

**Batched CPU physics.** UniLab realizes CPU-side throughput through backend-native batched environment execution: CPU workers advance environments at batch granularity and generate trajectories or transitions for the downstream learner.

**Backend contract.** The current system connects two practical CPU-side simulation backends under a shared runtime contract. MuJoCoUni provides a CPU-batched MuJoCo runtime backend; the MotrixSim backend maps the same task and runtime contract onto the MotrixSim physics and rendering stack.

**Task and randomization interface.** This contract covers task state, actions, observation-related data, reset and interval randomization hooks, terrain context, and playback capabilities. This design separates physics semantics from training throughput; the same learner binding can also target macOS, ROCm, and XPU.

## 4\. Experiments

We evaluate three questions: whether CPU simulation provides enough throughput, whether heterogeneous CPU-simulation / GPU-learning improves end-to-end wall-clock efficiency, and whether the result is robust across task families and algorithms.

### 4.1 Experimental Setup

Controlled comparisons use the same default Linux hardware: one NVIDIA RTX 4090 GPU, one AMD Ryzen 9 9950X3D CPU, and 64 GB of 4800 MT/s memory. The task set spans locomotion, motion tracking, manipulation, and manipulation-locomotion across quadruped, wheeled-quadruped, humanoid, and dexterous-hand embodiments. Algorithms are organized by synchronization constraints: PPO (strictly synchronized), APPO (near-on-policy with overlap), and FastSAC/FlashSAC (replay-based producer–consumer).

### 4.2 Can CPU Simulation Provide Enough Throughput?

In common robot-RL training settings, CPU physics does not necessarily provide lower throughput than GPU-based simulation; its relative advantage is more pronounced in workloads with complex contact and dexterous manipulation. Batched CPU simulation provides the simulator-side capacity required by the heterogeneous execution model.

![CPU simulation throughput](https://unilabsim.github.io/paper/assets/figures/Physics_step_over_backend.png)

Figure 4: CPU simulation throughput across representative robot control scenes. The figure establishes the simulator-side capacity that underlies the end-to-end training results.

<table><caption><strong>Table 2:</strong> CPU env-step throughput (<math>10^3</math> steps/s) by task and chip.</caption><thead><tr><th rowspan="2">Chip</th><th colspan="2">Go2</th><th colspan="2">G1</th><th colspan="2">Hand</th></tr><tr><th>MJ</th><th>Motrix</th><th>MJ</th><th>Motrix</th><th>MJ</th><th>Motrix</th></tr></thead><tbody><tr><td>A18 Pro</td><td>55.7</td><td>122.9</td><td>28.4</td><td>18.1</td><td>183.9</td><td>134.1</td></tr><tr><td>M5 Max</td><td>288.0</td><td>797.8</td><td>178.8</td><td>127.7</td><td>1118.4</td><td>982.9</td></tr><tr><td>R9-8945HX</td><td>246.2</td><td>704.2</td><td>154.6</td><td>113.6</td><td>434.1</td><td>542.2</td></tr><tr><td>TR-9980X</td><td>915.9</td><td>2662.7</td><td>517.9</td><td>410.4</td><td>1991.5</td><td>2622.6</td></tr><tr><td>i7-11800H</td><td>82.1</td><td>162.0</td><td>34.7</td><td>23.8</td><td>176.8</td><td>151.6</td></tr><tr><td>Xeon 8558</td><td>1002.4</td><td>847.2</td><td>424.6</td><td>379.5</td><td>2566.3</td><td>397.7</td></tr></tbody></table>

*Note.* Values are $10^3$ env steps/s; MJ = MuJoCoUni backend.

### 4.3 Can CPU-Sim / GPU-Learn Improve End-to-End Efficiency?

Given sufficient CPU-side throughput for strictly synchronized PPO, the next question is whether heterogeneous organization translates into end-to-end gains as data dependencies become looser. Once the runtime decouples the learner from the collector, these more loosely coupled settings obtain $3\text{--}10\times$ improvements in end-to-end training efficiency across multiple robot control tasks.

![End-to-end training efficiency](https://unilabsim.github.io/paper/assets/figures/training_efficiency.png)

Figure 5: End-to-end training efficiency on representative robot control tasks. Representative speedups: 3.3\\times on G1 Flip, 8.4\\times on G1 Walk Flat, and 11.0\\times on G1 Motion Tracking.

![Training-cycle placement ablation](https://unilabsim.github.io/paper/assets/figures/training_cycle_ablation.png)

Figure 6: Training-cycle placement ablation. Holosoma is the FastSAC codebase used here, and MjWarp is its MuJoCo Warp backend. The figure compares where simulation collection and learning are placed during one learner cycle.

![To-real experiment overview](https://unilabsim.github.io/paper/assets/figures/deployment.png)

Figure 7: To-real experiment overview across six real-robot tasks.

### 4.4 Dexterous In-Hand Rotation as a Systems Stress Test

SharpaWaveHand in-hand rotation adds contact-rich evidence beyond locomotion and motion tracking. In this task, the CPU MuJoCo version trains better, and UniLab reaches stronger HORA teacher policies within a shorter wall-clock budget. The task uses a 22-DOF tactile hand to rotate a randomized free object and shows that UniLab supports dense simulation, stable learning, and different synchronization constraints in dexterous teacher training.

### 4.5 Cross-Platform Evidence

Finally, we report Apple macOS, AMD ROCm, and Intel XPU results to show practical trainability outside a single CUDA-centric setup, without claiming absolute throughput parity with the main Linux/CUDA workstation. Cross-platform execution is a practical consequence of the UniLab interface design.

![Cross-platform training](https://unilabsim.github.io/paper/assets/figures/platform_reward.png)

Figure 8: Cross-platform training overview on representative devices. The figure shows training curves and final performance on different platforms.

| Device | FastSAC / G1 WBT | FastSAC / G1 Walk | FlashSAC / Go2 Joy. | PPO / G1 Flip |
| --- | --- | --- | --- | --- |
| RTX 4090 (Baseline) | 58.8 | 18.3 | 6.0 | 109.0 |
| RTX 4090 + AMD 9950X3D | 18.5 | 3.0 | 1.1 | 16.4 |
| AMD 8060S + AMD AI MAX 395 | 33.6 | 9.4 | 4.2 | 19.6 |
| M5 Max | 75.0 | 18.8 | 4.5 | 16.8 |

## 5\. Conclusion

This paper presented UniLab, a heterogeneous CPU-simulation / GPU-learning architecture for robot RL. By coordinating data movement, buffering, and synchronization through a unified runtime, UniLab improves end-to-end training efficiency by $3\text{--}10\times$ across multiple robot embodiments, control workloads, and practical algorithms, while reducing dependence on the NVIDIA CUDA-based software stack and supporting Apple macOS, AMD ROCm, and Intel XPU backends. These results show that efficient training depends on high-throughput, well-coordinated simulation-learning execution, rather than requiring physics to reside on the GPU; UniLab therefore provides a systems counterexample showing that the design space for efficient training is broader than the current GPU-centric default suggests.

## 6\. Discussion

Our claim is not that GPU-resident simulation is obsolete. GPU simulation may remain preferable when simulator throughput is no longer the bottleneck or when larger accelerator-rich configurations are a better fit. UniLab broadens the design space for simulation-dominated robot control.

The speed of a GPU-centric stack comes from two coupled designs: simulation, rollout collection, and learning share a low-overhead execution path, while the physics backend is organized as GPU-friendly parallel computation. The former is a training-system organization principle; the latter is one hardware path for realizing it. This path is effective for regular, dense, and statically shaped computation, but dynamic contacts, sparse interactions, collision handling, and constraint solving can increase backend engineering pressure. Thus, this paper does not challenge the value of GPU simulators; it challenges the necessity claim that efficient robot RL training must use GPU-resident physics.

## 7\. Limitations

The main limitations follow from three assumptions. First, UniLab is most advantageous when training is simulation-dominated and simulation can be meaningfully decoupled from learning; on strictly synchronized pipelines or vision-based workloads, CPU/GPU decoupling may yield smaller gains. Second, our claim concerns end-to-end training efficiency in a controlled single-CPU/single-GPU setting, not absolute peak throughput at extreme scale. Third, the current implementation focuses on rigid-body robot control rather than deformable objects, soft bodies, or fluids. Future work should extend the same runtime analysis to vision-dominated tasks, larger systems, and non-rigid physics.

## Acknowledgments

We thank Apple and AMD for providing hardware platforms for development and evaluation, and for assisting with platform adaptation. We are also sincerely grateful to the mjlab team for open-sourcing their excellent work, whose engineering practices provided valuable reference for this project. We also thank early users of UniLab and the students in Tsinghua University's Spring 2026 Deep Reinforcement Learning course for their use and feedback.

## References

Click to expand references (34 entries)

## Citation

```
@article{jia2026unilab,
  title         = {UniLab: A Heterogeneous Architecture for Robot RL Beyond GPU-Dominant Paradigms},
  author        = {Yufei Jia and Zhanxiang Cao and Mingrui Yu and Heng Zhang and Shenyu Chen and Dixuan Jiang and Meng Li and Xiaofan Li and Yiyang Liu and Junzhe Wu and Zheng Li and XiLin Fang and Ting-Yu Tsui and Shengcheng Fu and Haoyang Li and Anqi Wang and Zifan Wang and Dongjie Zhu and Chenyu Cao and Zhenbiao Huang and Ziang Zheng and Jie Lu and Xin Ma and Zhengyang Wei and Xiang Zhao and Tianyue Zhan and Ye He and Yuxiang Chen and Yizhou Jiang and Yue Li and Haizhou Ge and Yuhang Dong and Fan Jia and Ziheng Zhang and Meng Zhang and Xiwa Deng and Zhixing Chen and Hanyang Shao and Chenxin Dong and Yixuan Li and Yizhi Chen and Bokui Chen and Kaifeng Zhang and Hanqing Cui and Yusen Qin and Ruqi Huang and Lei Han and Tiancai Wang and Xiang Li and Yue Gao and Guyue Zhou},
  journal       = {arXiv preprint arXiv:2605.30313},
  note          = {Accepted at CoRL 2026},
  year          = {2026},
  url           = {https://arxiv.org/abs/2605.30313}
}
```

[^1]: V. Makoviychuk, L. Wawrzyniak, Y. Guo, M. Lu, K. Storey, M. Macklin, D. Hoeller, N. Rudin, A. Allshire, A. Handa, et al. Isaac Gym: High performance GPU-based physics simulation for robot learning. *arXiv preprint arXiv:2108.10470*, 2021.

[^2]: M. Mittal, P. Roth, J. Tigue, A. Richard, O. Zhang, P. Du, A. Serrano-Muñoz, X. Yao, R. Zurbrügg, N. Rudin, et al. Isaac Lab: A GPU-accelerated simulation framework for multi-modal robot learning. *arXiv preprint arXiv:2511.04831*, 2025.

[^3]: K. Zakka, B. Tabanpour, Q. Liao, M. Haiderbhai, S. Holt, J. Y. Luo, A. Allshire, E. Frey, K. Sreenath, L. A. Kahrs, et al. MuJoCo Playground. *arXiv preprint arXiv:2502.08844*, 2025.

[^4]: S. Tao, F. Xiang, A. Shukla, Y. Qin, X. Hinrichsen, X. Yuan, C. Bao, X. Lin, Y. Liu, T. Chan, et al. ManiSkill3: GPU parallelized robotics simulation and rendering for generalizable embodied AI. *Robotics: Science and Systems*, 2025.

[^5]: Genesis Authors. Genesis: A generative and universal physics engine for robotics and beyond, December 2024.

[^6]: J. Weng, M. Lin, S. Huang, B. Liu, D. Makoviichuk, V. Makoviychuk, Z. Liu, Y. Song, T. Luo, Y. Jiang, et al. EnvPool: A highly parallel reinforcement learning environment execution engine. *NeurIPS*, 35:22409–22421, 2022.

[^7]: Z. Wu, E. Liang, M. Luo, S. Mika, J. E. Gonzalez, and I. Stoica. RLlib Flow: Distributed reinforcement learning is a dataflow problem. *NeurIPS*, 2021.

[^8]: J. Weng, H. Chen, D. Yan, K. You, A. Duburcq, M. Zhang, Y. Su, H. Su, and J. Zhu. Tianshou: A highly modularized deep reinforcement learning library. *JMLR*, 23(267):1–6, 2022.

[^9]: J. Suarez. PufferLib 2.0: Reinforcement learning at 1M steps/s. *Reinforcement Learning Journal*, 6:1378–1388, 2025.

[^10]: I. Akkaya, M. Andrychowicz, M. Chociej, M. Litwin, B. McGrew, A. Petron, A. Paino, M. Plappert, G. Powell, R. Ribas, et al. Solving Rubik's cube with a robot hand. *arXiv preprint arXiv:1910.07113*, 2019.

[^11]: Y. Kim, H. Oh, J. Lee, J. Choi, G. Ji, M. Jung, D. Youm, and J. Hwangbo. Not only rewards but also constraints: Applications on legged robot locomotion. *IEEE Transactions on Robotics*, 40:2984–3003, 2024.

[^12]: O. Pearce. Exploring utilization options of heterogeneous architectures for multi-physics simulations. *Parallel Computing*, 87:35–45, 2019.

[^13]: J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov. Proximal policy optimization algorithms. *arXiv preprint arXiv:1707.06347*, 2017.

[^14]: T. Haarnoja, A. Zhou, P. Abbeel, and S. Levine. Soft actor-critic: Off-policy maximum entropy deep reinforcement learning with a stochastic actor. *ICML*, pages 1861–1870, 2018.

[^15]: Y. Jia and J. Wu. MuJoCoUni: Persistent batched runtime primitives for MuJoCo. *arXiv preprint arXiv:2605.24922*, 2026.

[^16]: Motphys Team. MotrixSim: A physics simulation engine for robotics and embodied AI, 2026.

[^17]: C. D. Freeman, E. Frey, A. Raichuk, S. Girgin, I. Mordatch, and O. Bachem. Brax – a differentiable physics engine for large scale rigid body simulation. *arXiv preprint arXiv:2106.13281*, 2021.

[^18]: J. Liang, V. Makoviychuk, A. Handa, N. Chentanez, M. Macklin, and D. Fox. GPU-accelerated robotic simulation for distributed reinforcement learning. *CoRL*, pages 270–282, 2018.

[^19]: E. Todorov, T. Erez, and Y. Tassa. MuJoCo: A physics engine for model-based control. *IROS*, pages 5026–5033, 2012.

[^20]: J. Hwangbo, J. Lee, A. Dosovitskiy, D. Bellicoso, V. Tsounis, V. Koltun, and M. Hutter. Learning agile and dynamic motor skills for legged robots. *Science Robotics*, 4(26):eaau5872, 2019.

[^21]: G. B. Margolis and P. Agrawal. Walk these ways: Tuning robot control for generalization with multiplicity of behavior. *CoRL*, pages 22–31, 2023.

[^22]: G. B. Margolis, G. Yang, K. Paigwar, T. Chen, and P. Agrawal. Rapid locomotion via reinforcement learning. *IJRR*, 43(4):572–587, 2024.

[^23]: Z. Wang, Y. Jia, L. Shi, H. Wang, H. Zhao, X. Li, J. Zhou, J. Ma, and G. Zhou. Arm-constrained curriculum learning for loco-manipulation of a wheel-legged robot. *IROS*, pages 10770–10776, 2024.

[^24]: T. He, J. Gao, W. Xiao, Y. Zhang, Z. Wang, J. Wang, Z. Luo, G. He, N. Sobanbab, C. Pan, et al. ASAP: Aligning simulation and real-world physics for learning agile humanoid whole-body skills. *arXiv preprint arXiv:2502.01143*, 2025.

[^25]: Z. Cao, L. Yan, Y. Zhang, S. Chen, J. Ma, T. Zhan, S. Fu, Y. Jia, C. Lu, and Y. Gao. HiWET: Hierarchical world-frame end-effector tracking for long-horizon humanoid loco-manipulation. *arXiv preprint arXiv:2602.06341*, 2026.

[^26]: S. Bharthulwar, S. Tao, and H. Su. Staggered environment resets improve massively parallel on-policy reinforcement learning. *NeurIPS*, 38:133342–133375, 2026.

[^27]: A. A. Shahid, Y. Narang, V. Petrone, E. Ferrentino, A. Handa, D. Fox, M. Pavone, and L. Roveda. Scaling population-based reinforcement learning with GPU accelerated simulation. *arXiv preprint*, 2024.

[^28]: S. Fujimoto, H. Hoof, and D. Meger. Addressing function approximation error in actor-critic methods. *ICML*, pages 1587–1596, 2018.

[^29]: Y. Seo, C. Sferrazza, H. Geng, M. Nauman, Z.-H. Yin, and P. Abbeel. FastTD3: Simple, fast, and capable reinforcement learning for humanoid control. *arXiv preprint arXiv:2505.22642*, 2025.

[^30]: Y. Seo, C. Sferrazza, J. Chen, G. Shi, R. Duan, and P. Abbeel. Learning sim-to-real humanoid locomotion in 15 minutes. *arXiv preprint arXiv:2512.01996*, 2025.

[^31]: D. Kim, Y. Lee, M. Park, K. Kim, I. Nahendra, T. Seno, S. Min, D. Palenicek, F. Vogt, D. Kragic, et al. FlashSAC: Fast and stable off-policy reinforcement learning for high-dimensional robot control. *arXiv preprint arXiv:2604.04539*, 2026.

[^32]: M. Luo, J. Yao, R. Liaw, E. Liang, and I. Stoica. IMPACT: Importance weighted asynchronous architectures with clipped target networks. *arXiv preprint arXiv:1912.00167*, 2019.

[^33]: Google DeepMind. MuJoCo Warp (MJWarp), 2026.

[^34]: K. Zakka, Q. Liao, B. Yi, L. Le Lay, K. Sreenath, and P. Abbeel. mjlab: A Lightweight Framework for GPU-Accelerated Robot Learning. *arXiv preprint arXiv:2601.22074*, 2026.

[^35]: V. Makoviychuk, L. Wawrzyniak, Y. Guo, M. Lu, K. Storey, M. Macklin, D. Hoeller, N. Rudin, A. Allshire, A. Handa, et al. Isaac Gym: High performance GPU-based physics simulation for robot learning. *arXiv preprint arXiv:2108.10470*, 2021.

[^36]: M. Mittal, P. Roth, J. Tigue, A. Richard, O. Zhang, P. Du, A. Serrano-Muñoz, X. Yao, R. Zurbrügg, N. Rudin, et al. Isaac Lab: A GPU-accelerated simulation framework for multi-modal robot learning. *arXiv preprint arXiv:2511.04831*, 2025.

[^37]: K. Zakka, B. Tabanpour, Q. Liao, M. Haiderbhai, S. Holt, J. Y. Luo, A. Allshire, E. Frey, K. Sreenath, L. A. Kahrs, et al. MuJoCo Playground. *arXiv preprint arXiv:2502.08844*, 2025.

[^38]: S. Tao, F. Xiang, A. Shukla, Y. Qin, X. Hinrichsen, X. Yuan, C. Bao, X. Lin, Y. Liu, T. Chan, et al. ManiSkill3: GPU parallelized robotics simulation and rendering for generalizable embodied AI. *Robotics: Science and Systems*, 2025.

[^39]: Genesis Authors. Genesis: A generative and universal physics engine for robotics and beyond, December 2024.

[^40]: J. Weng, M. Lin, S. Huang, B. Liu, D. Makoviichuk, V. Makoviychuk, Z. Liu, Y. Song, T. Luo, Y. Jiang, et al. EnvPool: A highly parallel reinforcement learning environment execution engine. *NeurIPS*, 35:22409–22421, 2022.

[^41]: Z. Wu, E. Liang, M. Luo, S. Mika, J. E. Gonzalez, and I. Stoica. RLlib Flow: Distributed reinforcement learning is a dataflow problem. *NeurIPS*, 2021.

[^42]: J. Weng, H. Chen, D. Yan, K. You, A. Duburcq, M. Zhang, Y. Su, H. Su, and J. Zhu. Tianshou: A highly modularized deep reinforcement learning library. *JMLR*, 23(267):1–6, 2022.

[^43]: J. Suarez. PufferLib 2.0: Reinforcement learning at 1M steps/s. *Reinforcement Learning Journal*, 6:1378–1388, 2025.

[^44]: I. Akkaya, M. Andrychowicz, M. Chociej, M. Litwin, B. McGrew, A. Petron, A. Paino, M. Plappert, G. Powell, R. Ribas, et al. Solving Rubik's cube with a robot hand. *arXiv preprint arXiv:1910.07113*, 2019.

[^45]: Y. Kim, H. Oh, J. Lee, J. Choi, G. Ji, M. Jung, D. Youm, and J. Hwangbo. Not only rewards but also constraints: Applications on legged robot locomotion. *IEEE Transactions on Robotics*, 40:2984–3003, 2024.

[^46]: O. Pearce. Exploring utilization options of heterogeneous architectures for multi-physics simulations. *Parallel Computing*, 87:35–45, 2019.

[^47]: J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov. Proximal policy optimization algorithms. *arXiv preprint arXiv:1707.06347*, 2017.

[^48]: T. Haarnoja, A. Zhou, P. Abbeel, and S. Levine. Soft actor-critic: Off-policy maximum entropy deep reinforcement learning with a stochastic actor. *ICML*, pages 1861–1870, 2018.

[^49]: Y. Jia and J. Wu. MuJoCoUni: Persistent batched runtime primitives for MuJoCo. *arXiv preprint arXiv:2605.24922*, 2026.

[^50]: Motphys Team. MotrixSim: A physics simulation engine for robotics and embodied AI, 2026.

[^51]: C. D. Freeman, E. Frey, A. Raichuk, S. Girgin, I. Mordatch, and O. Bachem. Brax – a differentiable physics engine for large scale rigid body simulation. *arXiv preprint arXiv:2106.13281*, 2021.

[^52]: J. Liang, V. Makoviychuk, A. Handa, N. Chentanez, M. Macklin, and D. Fox. GPU-accelerated robotic simulation for distributed reinforcement learning. *CoRL*, pages 270–282, 2018.

[^53]: E. Todorov, T. Erez, and Y. Tassa. MuJoCo: A physics engine for model-based control. *IROS*, pages 5026–5033, 2012.

[^54]: J. Hwangbo, J. Lee, A. Dosovitskiy, D. Bellicoso, V. Tsounis, V. Koltun, and M. Hutter. Learning agile and dynamic motor skills for legged robots. *Science Robotics*, 4(26):eaau5872, 2019.

[^55]: G. B. Margolis and P. Agrawal. Walk these ways: Tuning robot control for generalization with multiplicity of behavior. *CoRL*, pages 22–31, 2023.

[^56]: G. B. Margolis, G. Yang, K. Paigwar, T. Chen, and P. Agrawal. Rapid locomotion via reinforcement learning. *IJRR*, 43(4):572–587, 2024.

[^57]: Z. Wang, Y. Jia, L. Shi, H. Wang, H. Zhao, X. Li, J. Zhou, J. Ma, and G. Zhou. Arm-constrained curriculum learning for loco-manipulation of a wheel-legged robot. *IROS*, pages 10770–10776, 2024.

[^58]: T. He, J. Gao, W. Xiao, Y. Zhang, Z. Wang, J. Wang, Z. Luo, G. He, N. Sobanbab, C. Pan, et al. ASAP: Aligning simulation and real-world physics for learning agile humanoid whole-body skills. *arXiv preprint arXiv:2502.01143*, 2025.

[^59]: Z. Cao, L. Yan, Y. Zhang, S. Chen, J. Ma, T. Zhan, S. Fu, Y. Jia, C. Lu, and Y. Gao. HiWET: Hierarchical world-frame end-effector tracking for long-horizon humanoid loco-manipulation. *arXiv preprint arXiv:2602.06341*, 2026.

[^60]: S. Bharthulwar, S. Tao, and H. Su. Staggered environment resets improve massively parallel on-policy reinforcement learning. *NeurIPS*, 38:133342–133375, 2026.

[^61]: A. A. Shahid, Y. Narang, V. Petrone, E. Ferrentino, A. Handa, D. Fox, M. Pavone, and L. Roveda. Scaling population-based reinforcement learning with GPU accelerated simulation. *arXiv preprint*, 2024.

[^62]: S. Fujimoto, H. Hoof, and D. Meger. Addressing function approximation error in actor-critic methods. *ICML*, pages 1587–1596, 2018.

[^63]: Y. Seo, C. Sferrazza, H. Geng, M. Nauman, Z.-H. Yin, and P. Abbeel. FastTD3: Simple, fast, and capable reinforcement learning for humanoid control. *arXiv preprint arXiv:2505.22642*, 2025.

[^64]: Y. Seo, C. Sferrazza, J. Chen, G. Shi, R. Duan, and P. Abbeel. Learning sim-to-real humanoid locomotion in 15 minutes. *arXiv preprint arXiv:2512.01996*, 2025.

[^65]: D. Kim, Y. Lee, M. Park, K. Kim, I. Nahendra, T. Seno, S. Min, D. Palenicek, F. Vogt, D. Kragic, et al. FlashSAC: Fast and stable off-policy reinforcement learning for high-dimensional robot control. *arXiv preprint arXiv:2604.04539*, 2026.

[^66]: M. Luo, J. Yao, R. Liaw, E. Liang, and I. Stoica. IMPACT: Importance weighted asynchronous architectures with clipped target networks. *arXiv preprint arXiv:1912.00167*, 2019.

[^67]: Google DeepMind. MuJoCo Warp (MJWarp), 2026.

[^68]: K. Zakka, Q. Liao, B. Yi, L. Le Lay, K. Sreenath, and P. Abbeel. mjlab: A Lightweight Framework for GPU-Accelerated Robot Learning. *arXiv preprint arXiv:2601.22074*, 2026.
