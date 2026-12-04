---
source_id: "SRC-robotics-812"
title: "Cléo: From Robot-Use To Robot-Dev Agents"
source_type: "research_project"
publisher: "Zhang et al. / Cléo"
source_date: "待验证"
url: "https://cleo.blog/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:14:15+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-812
---
# Cléo: From Robot-Use To Robot-Dev Agents

**TL;DR:** Robots should be fast and reactive. Existing robot-use agents are not. Robot-dev agents develop the full-stack robot policy. We build **Cléo**, a robot-dev agent that makes robots fast, agile, reactive, precise, and forceful, with *zero* task-specific human demos.

Robots operating in the real world require high-frequency control to respond to their surroundings in real time. Yet existing robot-use agents rely on slow, deliberative System 2 reasoning, often at the expense of real-time responsiveness. We believe agentic robotics should offer the same agility and precision as other robotic paradigms, without sacrificing the benefits of reasoning.

We introduce **robot-dev agents**, which do full-stack robot development with *zero* task-specific human demos. Instead of operating the robot, the agent builds the environment, generates data in it, trains a policy, and autonomously iterates this process to develop a policy that deploys in the real world. The agent reasons during development, and the robot runs a fast policy in the real world. This enables both deliberative reasoning and real-time responsiveness.

We build Cléo, a robot-dev agent. Its policies are fast, agile, reactive, precise, and forceful, across tasks from reactive control and precision manipulation to multi-arm coordination.

## From Robot-Use To Robot-Dev.

**A robot-use agent directly operates the robot.** At run time, a frontier-model agent decides what the robot does next [^1]. It can issue end-effector (EEF) commands directly, such as target gripper poses [^2], or use code as policy, i.e., write a control program, as in CaP-X [^3] and RATs [^4]. A generated program can execute a sequence of actions between agent calls. With either approach, execution on hardware will pause when the agent needs to reason and revise its plan mid-task.

**A robot-dev agent builds the dev stack, from the simulation environment to the policy that operates the robot.** The agent stays out of the control loop when that policy runs. During development, it can still act as a robot-use agent, but in simulation. Training amortizes the agent’s search across executions, while the deployed policy runs at a fixed cost per inference. This combines high-frequency control with the generality of frontier agents.

### Robot-Use Agent

Frontier  
agent

Actions or  
code

Robot

### Robot-Dev Agent

Frontier  
agent

Build

Robot-dev  
stack

Train

Real-time  
policy

Fast  
actions

Robot

A robot-use agent (left) controls the robot directly through actions or code. A robot-dev agent (right) builds a robot-dev stack to generate demonstrations in simulation. A policy trained on those demonstrations reads the robot’s observations and sends actions in real time.

A robot-dev agent can be built in many ways: in simulation or on real robots, with controllers or reinforcement learning, and with different kinds of policies. Cléo is one such agent: it builds the simulation itself and trains a policy on the demonstrations it generates there.

## Cléo: A Robot-Dev Agent.

Given a real-world task, Cléo builds a simulation, develops a teacher in it, trains a student policy on the teacher’s demonstrations, and deploys the student on the real robot. A frontier coding agent, such as GPT-6 Astra [^5] or Claude Opus 5.5 [^6], carries out this process.

**Real loop** Refine the simulationRefine DAgger data

Cléo repeats both loops over multiple rounds.

**Build The Simulation And Data.** From a single observation of the real scene, Cléo rebuilds it in simulation with agentic real2sim. There, an agent can read privileged state, pause, and run many trials. This makes a robot-use agent much stronger: with privileged state, Astra’s pickup success in simulation rises from 65.7% to 100% ([see chart](#pickup-success-title)). Cléo uses these advantages to generate training data with **zero task-specific human demos**. Depending on the task, it writes controllers or runs reinforcement learning. When a trial fails, it inspects the simulator state, revises its approach, and retries until the fix holds across many cases.

**Train The Policy.** The student learns from robot observations alone. We post-train π <sub>0.5</sub> [^8] to map camera images and robot state to joint actions. The policy is fast enough for real-time control and transfers from simulation to the real robot. We also train Qwen3.6-35B-A3B [^9] as a policy that outputs NAT-style [^10] action tokens, at about 83 ms per action chunk on an RTX 5090. Cléo also supports decision-making: a fine-tuned Qwen3.8-27B [^11] chooses the next skill.

**The Iterative Loops.** Cléo finds where the policy fails, makes a fix, and retrains. The sim loop needs no real robot, so it can run many times before each deployment. The real loop starts from real-robot rollouts. **Refine DAgger data.** Cléo finds where the student fails and lets the teacher take over from those states in simulation. The corrections become new training data. ENPIRE [^7] runs a similar loop on real robots. **Refine the simulation.** Real rollouts show what the simulation missed. When real cups landed outside the simulated range, Cléo widened the range.

**Real Deployment.** The final policy runs on the real robot in real time, with the agent out of the control loop. It takes about 45 ms per inference on our RTX 5090. The decision model runs asynchronously on a separate RTX 5090, at about 140 ms per decision. It talks to the policy in language: it picks the next skill and sends it to the policy as a text instruction.

More details: how the decision model and the System 1 policy work together

**Decision Policy** Qwen3.8-27Binference latency ~140 ms

skill instruction *language, async*

**System 1 Policy** π <sub>0.5</sub> or Qwen3.6-35B-A3Binference latency ~45 ms / ~83 ms

The decision policy can change the active skill while the System 1 policy keeps producing joint actions.

From the camera images, the decision policy decides whether to continue the current skill, request a fresh action prediction, return home, or give the System 1 policy a new skill instruction. Meanwhile, the System 1 policy keeps controlling the robot.

## Results On The Real Robot.

All demos run autonomously with policies from Cléo: the post-trained π <sub>0.5</sub> [^8] and Qwen3.8-27B [^11] models. Playback is at real-time (1×) speed, with slow-motion replays labeled.

### Pickup And Pick-And-Place

We start with pickup and pick-and-place, two skills that generalize across objects. All objects shown in the demos below were unseen during training.

<video controls="" aria-label="Robot picking up seven differently shaped objects"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/pickup.mp4?v=spiderman-photo-trim" type="video/mp4"></video>

Diverse object pickup.

<video controls="" aria-label="Robot cleaning up a desk by sorting objects into a tray"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/desk-pick-and-place.mp4?v=tray-view-match" type="video/mp4"></video>

Desk cleanup.

<video controls="" aria-label="Robot arranging food and a drink on a breakfast tray"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/dining-pick-and-place.mp4?v=tray-color-match" type="video/mp4"></video>

Preparing a breakfast tray.

#### How Pickup Improved Over Time

As Cléo refined the pickup policy over self-improvement loops, success improved in simulation and on the real robot. The sim-to-real gap narrowed over the last few checkpoints.

##### Pickup Success Rate

<svg viewBox="0 0 450 215" role="img" aria-labelledby="pickup-success-title" aria-describedby="pickup-success-title-desc"><desc id="pickup-success-title-desc">Pickup success by checkpoint with 95% Wilson confidence intervals. The base model has 0% success in both settings. Across V1 to V6, performance improves from 14.3% to 94.3% in simulation and from 18.3% to 88.3% on the real robot. Astra with privileged state solved 70 of 70 simulation cases (100%, interval 94.8–100%).</desc> <rect stroke="currentColor" fill="none" x="63" y="49.82" width="371" height="33.87"></rect><rect stroke="currentColor" fill="none" x="63" y="12" width="371" height="8.12"></rect><path stroke="currentColor" fill="none" d="M63 168H434 M63 129H434 M63 90H434 M63 51H434 M63 12H434"></path><path stroke="currentColor" fill="none" d="M63 12V168H434 M57 168H63 M57 129H63 M57 90H63 M57 51H63 M57 12H63 M69 168V172 M128.83 168V172 M188.67 168V172 M248.5 168V172 M308.33 168V172 M368.17 168V172 M428 168V172"></path><path stroke="currentColor" fill="none" d="M60 160.2H63 M60 152.4H63 M60 144.6H63 M60 136.8H63 M60 121.2H63 M60 113.4H63 M60 105.6H63 M60 97.8H63 M60 82.2H63 M60 74.4H63 M60 66.6H63 M60 58.8H63 M60 43.2H63 M60 35.4H63 M60 27.6H63 M60 19.8H63"></path><path stroke="currentColor" fill="none" d="M63 65.49H434"></path><path stroke="currentColor" fill="none" d="M63 12H434"></path><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,168 128.83,145.71 188.67,47.66 248.5,29.83 308.33,29.83 368.17,38.74 428,20.91"></polyline><path stroke="currentColor" fill="none" d="M66.5 168V159.88 M128.83 155.6V130.03 M188.67 64.96V34.76 M248.5 44.7V21.21 M308.33 44.7V21.21 M368.17 55.08V27.74 M428 33.52V15.5"></path><path stroke="currentColor" fill="none" d="M64.75 159.88H68.25"></path><path stroke="currentColor" fill="none" d="M126.03 155.6H131.63 M126.03 130.03H131.63 M185.87 64.96H191.47 M185.87 34.76H191.47 M245.7 44.7H251.3 M245.7 21.21H251.3 M305.53 44.7H311.13 M305.53 21.21H311.13 M365.37 55.08H370.97 M365.37 27.74H370.97 M425.2 33.52H430.8 M425.2 15.5H430.8"></path><circle cx="69" cy="168" r="3.2" data-tip="Base model · Simulation|0.0%"></circle><circle cx="128.83" cy="145.71" r="3.2" data-tip="V1 · Simulation|14.3% (10/70)|95% CI 7.9–24.3%"></circle><circle cx="188.67" cy="47.66" r="3.2" data-tip="V2 · Simulation|77.1% (54/70)|95% CI 66.1–85.4%"></circle><circle cx="248.5" cy="29.83" r="3.2" data-tip="V3 · Simulation|88.6% (62/70)|95% CI 79.0–94.1%"></circle><circle cx="308.33" cy="29.83" r="3.2" data-tip="V4 · Simulation|88.6% (62/70)|95% CI 79.0–94.1%"></circle><circle cx="368.17" cy="38.74" r="3.2" data-tip="V5 · Simulation|82.9% (58/70)|95% CI 72.4–89.9%"></circle><circle cx="428" cy="20.91" r="3.2" data-tip="V6 · Simulation|94.3% (66/70)|95% CI 86.2–97.8%"></circle></g><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,168 128.83,139.4 188.67,90 248.5,71.8 308.33,69.2 368.17,48.4 428,30.2"></polyline><path stroke="currentColor" fill="none" d="M71.5 168V158.61 M128.83 151.53V121.33 M188.67 109.13V70.87 M248.5 91.53V54.26 M308.33 88.93V51.97 M368.17 67.28V34.53 M428 46.6V21"></path><path stroke="currentColor" fill="none" d="M69.75 158.61H73.25"></path><path stroke="currentColor" fill="none" d="M126.03 151.53H131.63 M126.03 121.33H131.63 M185.87 109.13H191.47 M185.87 70.87H191.47 M245.7 91.53H251.3 M245.7 54.26H251.3 M305.53 88.93H311.13 M305.53 51.97H311.13 M365.37 67.28H370.97 M365.37 34.53H370.97 M425.2 46.6H430.8 M425.2 21H430.8"></path><circle stroke="currentColor" fill="none" cx="69" cy="168" r="3.9" data-tip="Base model · Real robot|0.0%"></circle><circle cx="128.83" cy="139.4" r="3.2" data-tip="V1 · Real robot|18.3% (11/60)|95% CI 10.6–29.9%"></circle><circle cx="188.67" cy="90" r="3.2" data-tip="V2 · Real robot|50.0% (30/60)|95% CI 37.7–62.3%"></circle><circle cx="248.5" cy="71.8" r="3.2" data-tip="V3 · Real robot|61.7% (37/60)|95% CI 49.0–72.9%"></circle><circle cx="308.33" cy="69.2" r="3.2" data-tip="V4 · Real robot|63.3% (38/60)|95% CI 50.7–74.4%"></circle><circle cx="368.17" cy="48.4" r="3.2" data-tip="V5 · Real robot|76.7% (46/60)|95% CI 64.6–85.6%"></circle><circle cx="428" cy="30.2" r="3.2" data-tip="V6 · Real robot|88.3% (53/60)|95% CI 77.8–94.2%"></circle></g><g dominant-baseline="central" text-anchor="end"><text x="53" y="168">0%</text> <text x="53" y="129">25%</text> <text x="53" y="90">50%</text> <text x="53" y="51">75%</text> <text x="53" y="12">100%</text> </g><g dominant-baseline="central" text-anchor="middle"><text x="69" y="183">Base model</text> <text x="128.83" y="183">V1</text> <text x="188.67" y="183">V2</text> <text x="248.5" y="183">V3</text> <text x="308.33" y="183">V4</text> <text x="368.17" y="183">V5</text> <text x="428" y="183">V6</text> <text x="248.5" y="203">Model version</text> <text x="15" y="90.0" transform="rotate(-90 15 90.0)">Success rate (%)</text></g></svg>

Success of each policy version in simulation (70 trials) and on the real robot (60 trials, with different objects). Astra, controlling the robot directly in simulation, succeeds 65.7% of the time, and 100% when given privileged simulator state. Error bars and shaded bands show 95% confidence intervals.

##### Model Inference Time on Successful Simulated Pickups

<svg viewBox="0 0 450 215" role="img" aria-labelledby="pickup-latency-title" aria-describedby="pickup-latency-title-desc"><desc id="pickup-latency-title-desc">Total model inference time per successful pickup in simulation, on a log scale. The VLA needs 0.32 to 0.61 seconds across versions; Astra needs 74.2 seconds on average (95% CI: 47.9 to 109.0 seconds), more than 100 times longer.</desc> <rect stroke="currentColor" fill="none" x="63" y="18.81" width="371" height="17.54"></rect><path stroke="currentColor" fill="none" d="M63 168H434 M63 118.88H434 M63 69.77H434 M63 20.65H434"></path><path stroke="currentColor" fill="none" d="M63 153.21H434 M63 144.57H434 M63 138.43H434 M63 133.67H434 M63 129.78H434 M63 126.49H434 M63 123.64H434 M63 121.13H434 M63 104.1H434 M63 95.45H434 M63 89.31H434 M63 84.55H434 M63 80.66H434 M63 77.37H434 M63 74.53H434 M63 72.01H434 M63 54.98H434 M63 46.33H434 M63 40.19H434 M63 35.43H434 M63 31.55H434 M63 28.26H434 M63 25.41H434 M63 22.9H434"></path><path stroke="currentColor" fill="none" d="M63 12V168H434 M57 168H63 M57 118.88H63 M57 69.77H63 M57 20.65H63 M69 168V172 M140.8 168V172 M212.6 168V172 M284.4 168V172 M356.2 168V172 M428 168V172"></path><path stroke="currentColor" fill="none" d="M60 153.21H63 M60 144.57H63 M60 138.43H63 M60 133.67H63 M60 129.78H63 M60 126.49H63 M60 123.64H63 M60 121.13H63 M60 104.1H63 M60 95.45H63 M60 89.31H63 M60 84.55H63 M60 80.66H63 M60 77.37H63 M60 74.53H63 M60 72.01H63 M60 54.98H63 M60 46.33H63 M60 40.19H63 M60 35.43H63 M60 31.55H63 M60 28.26H63 M60 25.41H63 M60 22.9H63"></path><path stroke="currentColor" fill="none" d="M63 27.01H434"></path><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,129.43 140.8,138.43 212.6,142.53 284.4,141.9 356.2,143.19 428,141.9"></polyline><path stroke="currentColor" fill="none" d="M69 132.43V127.11 M140.8 141.28V136.4 M212.6 145.29V140.68 M284.4 143.87V139.52 M356.2 144.57V141.28 M428 143.87V140.09"></path><path stroke="currentColor" fill="none" d="M66.2 132.43H71.8 M66.2 127.11H71.8 M138 141.28H143.6 M138 136.4H143.6 M209.8 145.29H215.4 M209.8 140.68H215.4 M281.6 143.87H287.2 M281.6 139.52H287.2 M353.4 144.57H359 M353.4 141.28H359 M425.2 143.87H430.8 M425.2 140.09H430.8"></path><circle cx="69" cy="129.43" r="3.2" data-tip="V1 · VLA (RTX 5090)|0.61 s per successful pickup|95% CI 0.53–0.68 s"></circle><circle cx="140.8" cy="138.43" r="3.2" data-tip="V2 · VLA (RTX 5090)|0.40 s per successful pickup|95% CI 0.35–0.44 s"></circle><circle cx="212.6" cy="142.53" r="3.2" data-tip="V3 · VLA (RTX 5090)|0.33 s per successful pickup|95% CI 0.29–0.36 s"></circle><circle cx="284.4" cy="141.9" r="3.2" data-tip="V4 · VLA (RTX 5090)|0.34 s per successful pickup|95% CI 0.31–0.38 s"></circle><circle cx="356.2" cy="143.19" r="3.2" data-tip="V5 · VLA (RTX 5090)|0.32 s per successful pickup|95% CI 0.30–0.35 s"></circle><circle cx="428" cy="141.9" r="3.2" data-tip="V6 · VLA (RTX 5090)|0.34 s per successful pickup|95% CI 0.31–0.37 s"></circle></g><g dominant-baseline="central" text-anchor="end"><text x="53" y="168">0.1</text> <text x="53" y="118.88">1</text> <text x="53" y="69.77">10</text> <text x="53" y="20.65">100</text> </g><g dominant-baseline="central" text-anchor="middle"><text x="69" y="183">V1</text> <text x="140.8" y="183">V2</text> <text x="212.6" y="183">V3</text> <text x="284.4" y="183">V4</text> <text x="356.2" y="183">V5</text> <text x="428" y="183">V6</text> <text x="248.5" y="203">Model version</text> <text x="15" y="90.0" transform="rotate(-90 15 90.0)">Inference time (s)</text></g></svg>

Total model inference time per successful pickup in simulation (log scale). The VLA needs about 0.3 s (25 ms per call); Astra needs 74 s on average. Error bars and the shaded band show 95% confidence intervals.

More details

##### Real-Robot Pickup Success By Object Difficulty

<svg viewBox="0 0 450 215" role="img" aria-labelledby="pickup-difficulty-title" aria-describedby="pickup-difficulty-title-desc"><desc id="pickup-difficulty-title-desc">Real-robot pickup success at V1 through V6, with 95% Wilson confidence intervals. In order, easy-object success was 16.7%, 60.0%, 90.0%, 83.3%, 93.3%, and 96.7%. Hard-object success was 20.0%, 40.0%, 33.3%, 43.3%, 60.0%, and 80.0%.</desc> <path stroke="currentColor" fill="none" d="M63 168H434 M63 129H434 M63 90H434 M63 51H434 M63 12H434"></path><path stroke="currentColor" fill="none" d="M63 12V168H434 M57 168H63 M57 129H63 M57 90H63 M57 51H63 M57 12H63 M69 168V172 M140.8 168V172 M212.6 168V172 M284.4 168V172 M356.2 168V172 M428 168V172"></path><path stroke="currentColor" fill="none" d="M60 160.2H63 M60 152.4H63 M60 144.6H63 M60 136.8H63 M60 121.2H63 M60 113.4H63 M60 105.6H63 M60 97.8H63 M60 82.2H63 M60 74.4H63 M60 66.6H63 M60 58.8H63 M60 43.2H63 M60 35.4H63 M60 27.6H63 M60 19.8H63"></path><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,142 140.8,74.4 212.6,27.6 284.4,38 356.2,22.4 428,17.2"></polyline><path stroke="currentColor" fill="none" d="M69 156.55V115.64 M140.8 101.98V50.36 M212.6 51.97V17.4 M284.4 64.36V23.45 M356.2 45.26V14.88 M428 38.01V12.92"></path><path stroke="currentColor" fill="none" d="M66.2 156.55H71.8 M66.2 115.64H71.8 M138 101.98H143.6 M138 50.36H143.6 M209.8 51.97H215.4 M209.8 17.4H215.4 M281.6 64.36H287.2 M281.6 23.45H287.2 M353.4 45.26H359 M353.4 14.88H359 M425.2 38.01H430.8 M425.2 12.92H430.8"></path><circle cx="69" cy="142" r="3.2" data-tip="V1 · Easy objects|16.7% (5/30)|95% CI 7.3–33.6%"></circle><circle cx="140.8" cy="74.4" r="3.2" data-tip="V2 · Easy objects|60.0% (18/30)|95% CI 42.3–75.4%"></circle><circle cx="212.6" cy="27.6" r="3.2" data-tip="V3 · Easy objects|90.0% (27/30)|95% CI 74.4–96.5%"></circle><circle cx="284.4" cy="38" r="3.2" data-tip="V4 · Easy objects|83.3% (25/30)|95% CI 66.4–92.7%"></circle><circle cx="356.2" cy="22.4" r="3.2" data-tip="V5 · Easy objects|93.3% (28/30)|95% CI 78.7–98.2%"></circle><circle cx="428" cy="17.2" r="3.2" data-tip="V6 · Easy objects|96.7% (29/30)|95% CI 83.3–99.4%"></circle></g><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,136.8 140.8,105.6 212.6,116 284.4,100.4 356.2,74.4 428,43.2"></polyline><path stroke="currentColor" fill="none" d="M69 153.17V109.8 M140.8 129.64V78.02 M212.6 138V88.1 M284.4 125.29V73.15 M356.2 101.98V50.36 M428 70.2V26.83"></path><path stroke="currentColor" fill="none" d="M66.2 153.17H71.8 M66.2 109.8H71.8 M138 129.64H143.6 M138 78.02H143.6 M209.8 138H215.4 M209.8 88.1H215.4 M281.6 125.29H287.2 M281.6 73.15H287.2 M353.4 101.98H359 M353.4 50.36H359 M425.2 70.2H430.8 M425.2 26.83H430.8"></path><circle cx="69" cy="136.8" r="3.2" data-tip="V1 · Hard objects|20.0% (6/30)|95% CI 9.5–37.3%"></circle><circle cx="140.8" cy="105.6" r="3.2" data-tip="V2 · Hard objects|40.0% (12/30)|95% CI 24.6–57.7%"></circle><circle cx="212.6" cy="116" r="3.2" data-tip="V3 · Hard objects|33.3% (10/30)|95% CI 19.2–51.2%"></circle><circle cx="284.4" cy="100.4" r="3.2" data-tip="V4 · Hard objects|43.3% (13/30)|95% CI 27.4–60.8%"></circle><circle cx="356.2" cy="74.4" r="3.2" data-tip="V5 · Hard objects|60.0% (18/30)|95% CI 42.3–75.4%"></circle><circle cx="428" cy="43.2" r="3.2" data-tip="V6 · Hard objects|80.0% (24/30)|95% CI 62.7–90.5%"></circle></g><g dominant-baseline="central" text-anchor="end"><text x="53" y="168">0%</text> <text x="53" y="129">25%</text> <text x="53" y="90">50%</text> <text x="53" y="51">75%</text> <text x="53" y="12">100%</text> </g><g dominant-baseline="central" text-anchor="middle"><text x="69" y="183">V1</text> <text x="140.8" y="183">V2</text> <text x="212.6" y="183">V3</text> <text x="284.4" y="183">V4</text> <text x="356.2" y="183">V5</text> <text x="428" y="183">V6</text> <text x="248.5" y="203">Model version</text> <text x="15" y="90.0" transform="rotate(-90 15 90.0)">Success rate (%)</text></g></svg>

Error bars show 95% Wilson confidence intervals from 30 trials per group and checkpoint (3 objects × 10 trials). Easy objects are the white squishy toy, dongle, and ping-pong paddle. Hard objects are keys, bracelet, and pliers.

##### Qwen3.6-35B-A3B + NAT Pickup Success (Sim)

<svg viewBox="0 0 450 215" role="img" aria-labelledby="pickup-qwen-title" aria-describedby="pickup-qwen-title-desc"><desc id="pickup-qwen-title-desc">Simulated pickup success of Qwen3.6-35B-A3B with a NAT-style action tokenizer, with 95% Wilson confidence intervals. The base model has 0% success. V1 reaches 25.7% (18 of 70), V2 31.4% (22 of 70), and V3 64.3% (45 of 70), close to Astra controlling the robot directly in simulation at 65.7%.</desc> <rect stroke="currentColor" fill="none" x="63" y="49.82" width="371" height="33.87"></rect><path stroke="currentColor" fill="none" d="M63 168H434 M63 129H434 M63 90H434 M63 51H434 M63 12H434"></path><path stroke="currentColor" fill="none" d="M63 12V168H434 M57 168H63 M57 129H63 M57 90H63 M57 51H63 M57 12H63 M69 168V172 M188.67 168V172 M308.33 168V172 M428 168V172"></path><path stroke="currentColor" fill="none" d="M60 160.2H63 M60 152.4H63 M60 144.6H63 M60 136.8H63 M60 121.2H63 M60 113.4H63 M60 105.6H63 M60 97.8H63 M60 82.2H63 M60 74.4H63 M60 66.6H63 M60 58.8H63 M60 43.2H63 M60 35.4H63 M60 27.6H63 M60 19.8H63"></path><path stroke="currentColor" fill="none" d="M63 65.49H434"></path><g><polyline stroke-opacity="0.2" stroke="currentColor" points="69,168 188.67,127.89 308.33,118.97 428,67.71"></polyline><path stroke="currentColor" fill="none" d="M69 168V159.88 M188.67 141.59V110.24 M308.33 134.05V100.88 M428 85.96V51.79"></path><path stroke="currentColor" fill="none" d="M66.2 159.88H71.8 M185.87 141.59H191.47 M185.87 110.24H191.47 M305.53 134.05H311.13 M305.53 100.88H311.13 M425.2 85.96H430.8 M425.2 51.79H430.8"></path><circle cx="69" cy="168" r="3.2" data-tip="Base model · Qwen3.6-35B-A3B + NAT|0.0% (0/70)|95% CI 0.0–5.2%"></circle><circle cx="188.67" cy="127.89" r="3.2" data-tip="V1 · Qwen3.6-35B-A3B + NAT|25.7% (18/70)|95% CI 16.9–37.0%"></circle><circle cx="308.33" cy="118.97" r="3.2" data-tip="V2 · Qwen3.6-35B-A3B + NAT|31.4% (22/70)|95% CI 21.8–43.0%"></circle><circle cx="428" cy="67.71" r="3.2" data-tip="V3 · Qwen3.6-35B-A3B + NAT|64.3% (45/70)|95% CI 52.6–74.5%"></circle></g><g dominant-baseline="central" text-anchor="end"><text x="53" y="168">0%</text> <text x="53" y="129">25%</text> <text x="53" y="90">50%</text> <text x="53" y="51">75%</text> <text x="53" y="12">100%</text> </g><g dominant-baseline="central" text-anchor="middle"><text x="69" y="183">Base model</text> <text x="188.67" y="183">V1</text> <text x="308.33" y="183">V2</text> <text x="428" y="183">V3</text> <text x="248.5" y="203">Model version</text> <text x="15" y="90.0" transform="rotate(-90 15 90.0)">Success rate (%)</text></g></svg>

Pickup success in simulation (70 trials per version) for Qwen3.6-35B-A3B [^9], fine-tuned to output NAT-style [^10] action tokens. By V3 it succeeds 64.3% of the time, on par with Astra controlling the robot directly (65.7%). Error bars and the shaded band show 95% confidence intervals.

### Reactive Skills

Beyond simple pick-and-place, we turn to something more reactive. In air hockey and ping-pong, the robot has to track a moving puck or ball and react in time to hit it.

<video controls="" aria-label="Two robot arms rally in air hockey, with 0.25× replays from the shot to the goal"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/air-hockey.mp4?v=rallies-swapped" type="video/mp4"></video>

Two robot arms rally in air hockey.

<video controls="" aria-label="The robot transfers the paddle to its left gripper, picks up the ball, and juggles it"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/ping-pong.mp4?v=matched-view" type="video/mp4"></video>

Ping-pong paddle and ball pickup, then juggling.

### Precision Manipulation

Beyond reacting quickly, many tasks need millimeter precision. In the tool-bit series, the robot hands a small bit from one gripper to the other, then picks up a tool handle to align and insert a pin. In the flashlight series, it puts the battery and cap into a flashlight, then twists the cap until the light switches on.

#### Tool-Bit Series

<video controls="" aria-label="A robot picks up a bit and passes it from one gripper to the other"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/bit-handoff.mp4" type="video/mp4"></video>

Bit pickup and handover between grippers.

<video controls="" aria-label="Robot grippers pick up the tool handle, then align and insert a pin"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/bit-handle-pickup-and-insertion.mp4" type="video/mp4"></video>

Picking up the tool handle, then aligning and inserting a pin.

#### Flashlight Series

<video controls="" aria-label="Robot grippers picking up and assembling flashlight components"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/flashlight-assembly.mp4?v=cap1-zoom-grade" type="video/mp4"></video>

Picking up and inserting the battery and cap.

<video controls="" aria-label="Robot grippers turning the flashlight cap until the light switches on"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/flashlight-twist.mp4" type="video/mp4"></video>

Twisting the flashlight cap until the light switches on.

### Forceful Manipulation

Other tasks need the right amount of force. The robot pulls the cap off a marker, pushes it back on firmly, keeps the marker pressed to a whiteboard while writing “BAIR”, and tosses a pen into a cup.

<video controls="" aria-label="Two robot grippers removing a marker cap"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/marker-uncapping.mp4" type="video/mp4"></video>

Uncapping a marker.

<video controls="" aria-label="Robot writing BAIR on a whiteboard"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/whiteboard.mp4" type="video/mp4"></video>

Writing “BAIR” on a whiteboard.

<video controls="" aria-label="Two robot grippers putting the cap back onto a marker"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/marker-capping.mp4" type="video/mp4"></video>

Capping a marker.

<video controls="" aria-label="A robot tosses a pen into a cup"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/pen-toss.mp4?v=pickup-zoom" type="video/mp4"></video>

Tossing a pen into a cup.

### Six-Arm Coordination

Robot-dev agents can also provide demonstrations that are hard to get from humans. This robot has six arms, too many for people to teleoperate together. Cléo still generates demonstrations for it, and the six arms sort and stack cups around a shared table without colliding.

<video controls="" aria-label="Six robot arms sorting and stacking cups in the first trial"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/cup-stacking-midview-1.mp4" type="video/mp4"></video>

Sorting and stacking cups in a shared workspace.

<video controls="" aria-label="Six robot arms sorting and stacking cups from a different starting layout"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/cup-stacking-midview-2.mp4" type="video/mp4"></video>

Sorting and stacking cups from a different starting layout.

## Limitations.

While robot-dev agents show promise, our experiments with Cléo reveal key remaining challenges.

**Complex objects are hard to simulate.** Rope and paper deform in ways that are hard to model accurately, so a policy that works in simulation may not transfer to the real robot.

<video controls="" aria-label="Robot arms handling a rope, on the real robot on the left and in simulation on the right"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/limit-rope.mp4?v=pull" type="video/mp4"></video>

Rope: the same plan on the real robot (left) and in simulation (right). The real recording ends at 14 s.

<video controls="" aria-label="Robot arms folding a sheet of paper, on the real robot on the left and in simulation on the right"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/limit-paper.mp4?v=nohand" type="video/mp4"></video>

Paper: an adjusted replay on the real robot (left) and simulation with grasp assist (right), 2×.

**Complex tasks are hard to solve zero-shot.** For tasks such as tying a shoelace [^12] or folding a box [^13], an agent cannot yet write a working policy zero-shot, even in simulation. It needs video examples in context or human guidance on how to do the task.

<video controls="" aria-label="Simulated robot arms tightening a shoelace bow"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/limit-shoelace.mp4?v=full" type="video/mp4"></video>

Tying a shoelace in simulation (2×), with a reference video 12 and guidance from human instructions.

<video controls="" aria-label="Simulated robot arms closing a cardboard box"><source data-src="https://www.junyi42.com/rats-enpire/blog-assets/v2/limit-fold-box.mp4?v=v6" type="video/mp4"></video>

Folding a box in simulation (2×), with a reference video 13 and guidance from human instructions.

## The Era Of Robot-Dev Agents.

Robot-dev agents will be autonomous full-stack robot policy developers. They develop policies that run in real time with the agent out of the control loop, so the robot doesn’t need to wait for the agent to reason. They also keep the generality of frontier models: the same agent can generalize to new tasks by developing a new stack for each one. They also make better use of the capabilities of frontier models. A coding agent can solve tasks more effectively in simulation than on a real robot: it has access to privileged state, can pause and inspect trials, and can run many attempts in parallel. This allows it to generate successful demonstrations quickly and at scale, even for tasks where real-world rollouts have low success rates.

What happens as frontier models get even stronger? They will power better agentic systems. For robot-dev agents, this could mean that the full robotics development stack gets better. For example, it could mean better simulation: agents could model harder objects and contacts, such as rope and paper, so tasks that are out of reach today become possible. It could mean better code as policy in simulation: agents could write teachers that solve more dexterous tasks, solve them faster, and generate data at a larger scale. Agents could even design better policy architectures, for example by learning to design action policies for the real world on their own.

We believe robot-dev agents are the new path for frontier models to finally reach the physical world.

## References.

**About the name.** Cléo  takes its name from Agnès Varda’s *Cléo from 5 to 7* [^14], a film that unfolds in *near real time* —ninety minutes of screen time for ninety minutes in Paris—as Cléo moves from passively waiting and being watched to becoming an agent on her own terms, taking off her wig and heading out into Paris alone. Our robots make the same turn: instead of passively imitating human teleoperators, coding agents explore simulation and generate their own demonstrations at their own pace. On the real robot, the distilled policy leaves the rehearsal room behind and moves at 1× speed—real time, no speed-up, no pause cuts. [The Criterion Collection](https://www.criterion.com/films/244-cleo-from-5-to-7)

```
@misc{cleo,
  title        = {Cl{\'e}o: From Robot-Use To Robot-Dev Agents},
  author       = {Zhang, Junyi and Xiao, Wenli and Wang, Zihan and Ge, Jiaxin and Fu, Chuyao
                  and Jiang, Haozhe and Zheng, Ken and Yin, Shaofeng and Li, Xiuyu and Abbeel, Pieter
                  and Shi, Guanya and Darrell, Trevor and Kanazawa, Angjoo and Feng, Haiwen},
  howpublished = {\url{https://cleo.blog/}},
  note         = {Blog post},
  year         = {2026}
}
```

[^1]: Phillip Isola. [Robot-Use Agents](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html). 2026.

[^2]: RoboCurve. [GPT-6 Astra on robot arms](https://openai.robocurve.org/gpt-6-astra/). 2026.

[^3]: Fu et al. [CaP-X: A Framework for Benchmarking and Improving Coding Agents for Robot Manipulation](https://arxiv.org/abs/2603.22435). ICML 2026.

[^4]: Zhang et al. [Playful Agentic Robot Learning](https://arxiv.org/abs/2606.19419) (RATs). CoRL 2026.

[^5]: OpenAI. [GPT-6 Astra](https://openai.com/index/gpt-6-astra/). 2026.

[^6]: Anthropic. [Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5). 2026.

[^7]: Xiao et al. [ENPIRE: Agentic Robot Policy Self-Improvement in the Real World](https://arxiv.org/abs/2606.19980). CoRL 2026.

[^8]: Black et al. [π <sub>0.5</sub>: a Vision-Language-Action Model with Open-World Generalization](https://arxiv.org/abs/2504.16054). CoRL 2025.

[^9]: Qwen Team. [Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B). Model card.

[^10]: Jawaid et al. [NAT: Scaling Causal Neural Action Tokenizers Across Embodiments](https://arxiv.org/abs/2611.28873). arXiv 2026.

[^11]: Qwen Team. [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B). Model card.

[^12]: Zhao et al. [ALOHA Unleashed: A Simple Recipe for Robot Dexterity](https://arxiv.org/abs/2410.13126). CoRL 2024.

[^13]: Allshire et al. [Scalable Behavior Cloning with Open Data, Training, and Evaluation](https://arxiv.org/abs/2606.27375) (ABC). CoRL 2026.

[^14]: Agnès Varda, dir. [*Cléo from 5 to 7*](https://www.bfi.org.uk/film/7463ef92-3d4f-5cba-a9a5-5bf971fd2238/cleo-from-5-to-7). Film, 1962.
