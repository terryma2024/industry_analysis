---
source_id: "SRC-robotics-809"
title: "Embodied-Harness Official Project Page"
source_type: "research_project"
publisher: "Embodied-Harness 论文作者"
source_date: "待验证"
url: "https://embodied-harness.github.io/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-01T07:17:54+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-809
---
# Embodied-Harness Official Project Page

## Embodied-Harness

Towards Recursive Self-Improvement  
for Robotic Manipulation

Zhenxuan Fan <sup>1</sup>, Zhuoya Wang <sup>2</sup>, Yuqian Yuan <sup>1</sup>, Wenqiao Zhang <sup>1†</sup>, Juncheng Li <sup>1</sup>, Jun Xiao <sup>1</sup>, Siliang Tang <sup>1</sup>, Yueting Zhuang <sup>1</sup>

<sup>1</sup> Zhejiang University  
<sup>2</sup> Huazhong University of Science and Technology  
† Corresponding author

![Isometric schematic of an articulated arm with a parallel gripper above a block.](https://embodied-harness.github.io/assets/arm.webp)

⌖ Robot manipulation SCHEMATIC VIEW

RoboTwin 2.0 / C2R **82.4 *%***

RoboSPA **76.7 *%***

RMBench **94.4 *%***

Real-world **96.7 *%***

## Embodied-Harness at a glance.

![Figure 1 shows the Actor and Reflector exchanging evidence and guidance, successive attempts correcting manipulation errors, and success rates on three benchmarks.](https://embodied-harness.github.io/assets/figure-1.png)

Figure 1. Agent collaboration, harness refinement, and benchmark performance. Full resolution

## How the executionharness improves

A failed attempt can tell a robot which operation to change and when to change it.

Embodied-Harness pairs two frozen vision-language agents. During an attempt, the **Actor** uses the current harness to execute robot commands. Afterward, the **Reflector** traces the outcome back to specific actions. What changes across attempts is the operational guidance in the harness: instructions about how to perform a manipulation and the conditions under which those instructions apply.

![Paper diagram of the Actor’s control loop, hierarchical memory, and evidence-based reflection.](https://embodied-harness.github.io/assets/framework.png)

Figure 2. The Actor executes each step. The Reflector uses the completed attempt to refine the harness. Full resolution

### Execute and remember

At each step, the Actor reads camera observations and robot state, then issues one of five commands: `move`, `rotate`, `point`, `gripper`, or `home`. For end-effector motion, the harness converts the arguments into a target pose and uses inverse kinematics to obtain a joint configuration.

Short-term working memory keeps two views of the episode. A compact summary tracks completed subgoals, pending operations, and constraints. A chronological record preserves observations, states, actions, and feedback so the Actor can adjust its next move and the Reflector can later inspect a particular step.

### Diagnose from the trace

After each attempt, the Reflector compares the task instruction with what actually happened. It reads the trajectory and outcome alongside the current harness and long-term experiential memory. Task-specific memory supplies previous outcomes, diagnoses, and fixes for the same task. Cross-task memory supplies principles drawn from related tasks, such as how to coordinate a transfer or verify contact.

The Reflector assigns each diagnosis to one of five categories: contact and pose control, motion and coordination, task protocol and completion, spatial grounding, or state tracking and recovery.

### Refine the next attempt

The Reflector turns its diagnosis into candidate guidance that names the operation to adjust and specifies when the adjustment applies. The update reconciles this guidance with accumulated experience, retaining effective instructions and revising conflicting ones.

The Actor executes the next attempt with the revised harness. That attempt produces a new trace, giving the Reflector evidence to refine the guidance again. Both agents keep the same model parameters throughout.

## Performance across settings.

Compare success rates under environmental variation, spatial and long-horizon reasoning, and memory-dependent manipulation.

## On the robot.

The Piper robotic arm completed 29 of 30 evaluation episodes across three multi-step tasks. Select a task to inspect its execution sequence.
