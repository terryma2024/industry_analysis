---
source_id: "SRC-robotics-824"
title: "SuperMimic Scaling Humanoid Whole-Body Control with One Differentiable World Model"
source_type: "preprint"
publisher: "Liao et al. / arXiv"
source_date: "2026"
url: "https://arxiv.org/abs/2610.28480"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/preprint
  - evidence/s
aliases:
  - SRC-robotics-824
---
# SuperMimic Scaling Humanoid Whole-Body Control with One Differentiable World Model

## Computer Science > Robotics

## Title:SuperMimic: Scaling Humanoid Whole-Body Control with One Differentiable World Model

[View PDF](https://arxiv.org/pdf/2610.28480)

> Abstract:Tracking large human-motion datasets has become the dominant route to general, expressive humanoid whole-body control, but scaling across many motions is expensive. Current pipelines use model-free reinforcement learning, either merging per-motion specialists through lossy distillation, or brute-forcing a single policy with cluster-scale compute. SuperMimic amortizes learning across all motions with one differentiable world model of their shared dynamics, fit from logged transitions of a standard rigid-body simulator. The world model and the tracking policy train together in one loop, and backpropagation-through-time over short imagined rollouts gives the policy analytic gradients. Fast imagined rollouts and analytic gradients make policy learning efficient. In 3 hours on a single GPU, SuperMimic surpasses the return of a state-of-the-art motion tracker baseline trained for 7 days on 128 GPUs. It reduces GPU-hours by more than $1000\times$ and fails on only 25 of 129,514 benchmark motions, versus 179 failures for the baseline. After 9.8 hours on two GPUs, SuperMimic achieves zero failures. From 1 to 264 hours of motion, the world model's prediction error stays stable, and GPU-hours to a target return grow slowly. Our policy transfers to a physical Unitree G1 across diverse and acrobatic motions. SuperMimic removes compute as the bottleneck to scaling humanoid whole-body control, making it practical to measure motion-tracking scaling laws.

| Comments: |  |
| --- | --- |
| Subjects: | Robotics (cs.RO) |
| Cite as: | [arXiv:2610.28480](https://arxiv.org/abs/2610.28480) \[cs.RO\] |
|  | (or [arXiv:2610.28480v3](https://arxiv.org/abs/2610.28480v3) \[cs.RO\] for this version) |
|  | [https://doi.org/10.48550/arXiv.2610.28480](https://doi.org/10.48550/arXiv.2610.28480) |

## Submission history

From: Qiayuan Liao \[[view email](https://arxiv.org/show-email/901508b9/2610.28480)\]  
**[\[v1\]](https://arxiv.org/abs/2610.28480v1)** Tue, 20 Oct 2026 16:29:30 UTC (2,834 KB)  
**[\[v2\]](https://arxiv.org/abs/2610.28480v2)** Mon, 9 Nov 2026 22:14:39 UTC (2,834 KB)  
**\[v3\]** Thu, 19 Nov 2026 04:11:04 UTC (2,835 KB)

[Which authors of this paper are endorsers?](https://arxiv.org/auth/show-endorsers/2610.28480) | Disable MathJax ([What is MathJax?](https://info.arxiv.org/help/mathjax.html))
