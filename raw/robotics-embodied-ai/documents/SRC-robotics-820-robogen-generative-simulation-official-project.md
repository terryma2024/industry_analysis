---
source_id: "SRC-robotics-820"
title: "RoboGen Generative Simulation Official Project"
source_type: "research_project"
publisher: "Wang et al. / RoboGen"
source_date: "待验证"
url: "https://generativesimulation.github.io/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-820
---
# RoboGen Generative Simulation Official Project

## Abstract

We present RoboGen, a generative robotic agent that automatically learns diverse robotic skills at scale via generative simulation. RoboGen leverages the latest advancements in foundation and generative models. Instead of directly using or adapting these models to produce policies or low-level actions, we advocate for a generative scheme, which uses these models to automatically generate diversified tasks, scenes, and training supervisions, thereby scaling up robotic skill learning with minimal human supervision. Our approach equips a robotic agent with a self-guided propose-generate-learn cycle: the agent first proposes interesting tasks and skills to develop, and then generates corresponding simulation environments by populating pertinent objects and assets with proper spatial configurations. Afterwards, the agent decomposes the proposed high-level task into sub-tasks, selects the optimal learning approach (reinforcement learning, motion planning, or trajectory optimization), generates required training supervision, and then learns policies to acquire the proposed skill. Our work attempts to extract the extensive and versatile knowledge embedded in large-scale models and transfer them to the field of robotics. Our fully generative pipeline can be queried repeatedly, producing an endless stream of skill demonstrations associated with diverse tasks and environments.  

## RoboGen Pipeline

<video controls="" height="100%"><source src="https://generativesimulation.github.io/videos/pipeline_cropped.mp4" type="video/mp4"></video>  
RoboGen is a fully automated pipeline for endless and diverse skill acquisition. RoboGen pipeline consists of 4 stages: A) task proposal, B) scene generation, C) training supervision generation, and D) skill learning with generated information.

## Long-horizon task generation and learning

![](https://generativesimulation.github.io/assets/images/long-horizon.png)  
RoboGen is able to propose high-level tasks, generate corresponding environments, decompose the high-level goal into low-level subtasks, and then learn the sub-skills sequentially.

## RoboGen generated tasks, scenes, training supervisions, and learned skills

Please select an image below to view the results.

Select an image above to show the RoboGen results:

```python
RoboGen response shown within code block.
```
