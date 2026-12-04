---
source_id: "SRC-robotics-827"
title: "GS-Playground High-Throughput Photorealistic Simulator"
source_type: "research_project"
publisher: "Jia et al. / GS-Playground"
source_date: "2026"
url: "https://gsplayground.github.io/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-827
---
# GS-Playground High-Throughput Photorealistic Simulator

## GS-Playground: A High-Throughput Photorealistic Simulator for Vision-Informed Robot Learning

ACCEPTED AT RSS 2026

10000FPS

@ 640×480

2048

PARALLEL SCENES

Sim2Real

SMALLER SIM–REAL GAP ACROSS TASKS  
ZERO-SHOT ON REAL HARDWARE

<5min

FROM ONE RGB IMAGE  
TO SIM-READY ASSET

project overview

## GS-Playground Overview Video

A recorded walkthrough of GS-Playground, covering the system design, core capabilities, and representative results.

// Use controls to unmute audio · Click ⛶ for fullscreen with sound

key contributions

## Three Core Breakthroughs

GS-Playground addresses three fundamental bottlenecks that have prevented vision-centric robot learning from scaling.

CONTRIBUTION 01

### General-Purpose Embodied Simulation Platform

Custom parallel physics engine with full-scene native support for all robot morphologies, cross-platform, superior contact stability.

![Parallel embodied simulation preview: multi-quadruped rollout on structured terrain](https://gsplayground.github.io/assets/K1.png)

CPU/GPU Win/Linux/Mac Multi-Modal Sensors

CONTRIBUTION 02

### Memory-Efficient Batch 3DGS Rendering

10,000 FPS photorealistic rendering across 2,048 parallel scenes on a single GPU. 90%+ Gaussian compression, PSNR drop <0.05.

<video controls="" aria-label="High-throughput sensor-centric rendering preview: dense observations in a cluttered scene"><source src="https://gsplayground.github.io/assets/K2.mp4" type="video/mp4"></video>

10K FPS RLGK Sync SpeedySplat

CONTRIBUTION 03

### Automated "Sim-Ready" Real2Sim Workflow

Single RGB image → fully simulation-ready digital twin with 3DGS, mesh, 6D pose, in under 5 minutes. Zero manual modeling.

![Real2Sim workflow preview: lab setup bridging captured scenes into simulation-ready assets](https://gsplayground.github.io/assets/K3.gif)

Auto Segmentation 3DGS Assets Digital Twin

simulator comparison

<table><thead><tr><th>Simulators</th><th>Physics Engine</th><th>Batch Physics</th><th>VRAM Usage</th><th>Integrated Batch IK</th><th>Batch Renderer</th><th>Batch Render Fidelity</th><th>3DGS Env. Num.</th><th>Dynamic 3DGS Scene</th><th>3DGS Render FPS</th><th>Startup Speed</th><th>Physics Cross Platform</th></tr></thead><tbody><tr><td>MuJoCo/MJX</td><td>Brax/MJX</td><td>CPU/GPU</td><td><span>💰💰</span></td><td>✕</td><td>Madrona</td><td></td><td>—</td><td>—</td><td>—</td><td></td><td></td></tr><tr><td>IsaacLab</td><td>PhysX5</td><td>GPU</td><td><span>💰💰💰💰</span></td><td>✓</td><td>omni.RTX</td><td></td><td>—</td><td>—</td><td>—</td><td></td><td></td></tr><tr><td>ManiSkill</td><td>PhysX5</td><td>GPU</td><td><span>💰💰💰</span></td><td>✓</td><td>Vulkan SBR</td><td></td><td>—</td><td>—</td><td>—</td><td></td><td></td></tr><tr><td>Genesis</td><td>Taichi</td><td>GPU</td><td><span>💰💰</span></td><td>✓</td><td>Madrona</td><td></td><td>—</td><td>—</td><td>—</td><td></td><td></td></tr><tr><td colspan="12"></td></tr><tr><td>DISCOVERSE</td><td>MuJoCo</td><td>—</td><td>—</td><td>✕</td><td>—</td><td></td><td>1 ~ 4</td><td>✓</td><td>~650</td><td></td><td></td></tr><tr><td>GSWorld</td><td>PhysX5</td><td>—</td><td>—</td><td>✕</td><td>—</td><td></td><td>1</td><td>✓</td><td>—</td><td></td><td></td></tr><tr><td>GaussGym</td><td>PhysX4</td><td>GPU</td><td><span>💰</span></td><td>✕</td><td>GSplat</td><td></td><td>Up To 2048</td><td>✕</td><td>—</td><td></td><td></td></tr><tr><td colspan="12"></td></tr><tr><td>GS-Playground</td><td>Self-Dev.</td><td>CPU/GPU</td><td>—</td><td>✓</td><td>BatchSplat</td><td></td><td>Up To 2048</td><td>✓</td><td>~10k</td><td></td><td></td></tr></tbody></table>

// Note: (1) Batch Physics indicates supported hardware. (2) VRAM Usage uses more 💰 for higher VRAM (headless: physics only). (3) Batch Render Fidelity uses more eye icons for higher fidelity. (4) 3DGS Render FPS tested at 640×480 on RTX 4090 + i9-14900K. (5) Startup Speed uses more lightning icons for faster startup. (6) Physics Cross Platform: W/L/M.

Contribution 01

## General-Purpose Parallel Physics Engine

Full-scene native support — all robots, all tasks, all platforms.

A ground-up, cross-platform (Windows, Linux, macOS) parallel physics engine supporting both GPU and CPU backends. Uses a velocity-impulse formulation with Constraint Island parallelization for linear performance scaling. Provides high-fidelity physical dynamics and comprehensive sensor integration—RGB cameras, LiDAR, force/contact sensors—across diverse robot embodiments: quadrupeds, humanoids, manipulators.

// N=50 humanoids · single environment · AMD 9950X + RTX 5090

GS-Playground 1,015 FPS

MuJoCo 32 FPS

MjWarp 1.71 FPS ↯ collapse

32×

vs MuJoCo

~600×

vs MjWarp

3+

platforms

CPU/GPU Win/Linux/macOS MJCF LiDAR+Force

stability benchmark — mujoco vs gs-playground

MUJOCO

GSP

Grasp stability

MUJOCO

GSP

Interaction stability

MUJOCO

GSP

Large-compensation motion stability

complex-scene stability benchmark

![Complex multi-body scene](https://gsplayground.github.io/assets/C1/C1-4.png)

Complex Multi-Body Scene — Stable Equilibrium

![Store stability benchmark chart](https://gsplayground.github.io/assets/store_stability.png) ![Humanoid complexity benchmark chart](https://gsplayground.github.io/assets/humanoid_complexity_bench.png)

rendering fidelity comparison

<video controls="" aria-label="GS-Playground — diverse embodiments across tasks"><source src="https://gsplayground.github.io/assets/C2-1.mp4" type="video/mp4"></video>

real2sim2real simulator — sim vs real

SIM

REAL

SIM

REAL

SIM

REAL

Contribution 02

## Memory-Efficient Batch 3DGS Renderer

10,000 FPS — photorealistic rendering at unprecedented scale.

A specialized point-pruning strategy (inspired by PUP 3DGS and SpeedySplat) reduces Gaussians by over 90% while keeping the PSNR drop below 0.05—imperceptible to visuomotor policies. Rigid-Link Gaussian Kinematics (RLGK) binds Gaussian clusters to rigid bodies for zero-overhead, artifact-free dynamic rendering. The result: 2,048 scenes simultaneously at 10,000 FPS on a single RTX 4090.

10K

FPS @ 640×480

2048

Parallel scenes

90%

Gaussian pruned

RLGK — Rigid-Link Gaussian Kinematics

Binds 3D Gaussian clusters to physics rigid bodies. Visual state updates incur zero additional overhead—enabling perfect physics-render synchronization at any speed.

Batch-3DGS RLGK Zero-Overhead Sync SpeedySplat Pruning PSNR drop <0.05

render speed vs. isaac sim

![Render speed vs Isaac Sim chart](https://gsplayground.github.io/assets/render_speed_vs_isaac.png)

Contribution 03

## Automated "Sim-Ready" Real2Sim Pipeline

Photo → simulation in <5 minutes. Zero manual modeling.

Users input a single RGB image and receive a complete, simulation-ready digital twin— including 3DGS scene representation, object meshes, and sub-millimeter pose estimates— in under five minutes. The pipeline handles object detection, segmentation, background inpainting, 3DGS reconstruction, and scale-consistent pose alignment automatically.

INPUT Single RGB image

01 Object detection — Grounding DINO

02 Segmentation + Background inpainting — SAM2 + LaMa ~25s

03 3DGS + Mesh reconstruction — SAM-3D + AnySplat ~18s

04 Sub-millimeter pose alignment + 3DGS pruning

OUTPUT 3DGS + Mesh + 6D Pose — Sim-ready in <5 minutes

Grounding DINO SAM-3D AnySplat LaMa Inpainting

![Real2Sim pipeline overview](https://gsplayground.github.io/assets/C3.png)

Acknowledgments

## Joint Contributors

![Tsinghua University](https://gsplayground.github.io/assets/logos/partners/tsinghua-university.png) ![Institute for AI Industry Research, Tsinghua University](https://gsplayground.github.io/assets/logos/partners/air.png) ![Motphys](https://gsplayground.github.io/assets/logos/partners/motphys.png) ![Dexmal](https://gsplayground.github.io/assets/logos/partners/dexmal.png) ![DISCOVER Robotics](https://gsplayground.github.io/assets/logos/partners/discover-robotics.png) ![D-Robotics](https://gsplayground.github.io/assets/logos/partners/d-robotics.png) ![The Hong Kong University of Science and Technology (Guangzhou)](https://gsplayground.github.io/assets/logos/partners/hkust-gz.png) ![Beijing Institute of Technology](https://gsplayground.github.io/assets/logos/partners/bit.png) ![National University of Singapore](https://gsplayground.github.io/assets/logos/partners/nus.png) ![Harbin Institute of Technology, Shenzhen](https://gsplayground.github.io/assets/logos/partners/hitsz.png) ![Xi'an Jiaotong University](https://gsplayground.github.io/assets/logos/partners/xjtu.png) ![Nanjing University](https://gsplayground.github.io/assets/logos/partners/nju.png) ![Shanghai Jiao Tong University](https://gsplayground.github.io/assets/logos/partners/sjtu.png)

Yufei Jia <sup>*</sup>, Heng Zhang <sup>*</sup>, Ziheng Zhang <sup>*</sup>, Junzhe Wu <sup>*</sup>, Mingrui Yu <sup>*</sup>  
Zifan Wang, Dixuan Jiang, Zheng Li, Chenyu Cao, Zhuoyuan Yu, Xun Yang, Haizhou Ge  
Yuchi Zhang, Jiayuan Zhang, Zhenbiao Huang, Tianle Liu, Shenyu Chen, Jiacheng Wang, Bin Xie  
Xuran Yao, Xiwa Deng, Guangyu Wang, Jinzhi Zhang, Lei Hao, Zhixing Chen, Yuxiang Chen  
Anqi Wang, Hongyun Tian, Yiyi Yan, Zhanxiang Cao, Yizhou Jiang, Hanyang Shao, Yue Li, Lu Shi  
Bokui Chen, Wei Sui, Hanqing Cui, Yusen Qin, Ruqi Huang  
Lei Han <sup>†</sup>, Tiancai Wang <sup>†</sup>, Guyue Zhou <sup>†</sup>

\* Equal contribution · † Advising
