---
source_id: "SRC-robotics-814"
title: "The End of Robot Learning and The Last Research Agenda"
source_type: "research_essay"
publisher: "Kyle Vedder"
source_date: "待验证"
url: "https://vedder.io/misc/end_of_robot_learning.html"
evidence_grade: "C"
capture_method: "defuddle-html-without-embedded-tweet"
captured_at: "2026-12-04T01:14:15+00:00"
tags:
  - raw/source
  - source-type/research-essay
  - evidence/c
aliases:
  - SRC-robotics-814
---
# The End of Robot Learning and The Last Research Agenda

*TL;DR: Robot Learning is falling to The Bitter Lesson and will go the way of LLMs: large-scale pretraining via imitation learning and in-sim RL post-training. The Last Research Agenda is bringing RL into the training stack via real to (traditional) sim to real.*

## A Brief, Reductive, Slightly Wrong History of LLMs

“Next-token prediction” models have existed in concept since the 1940s\[[1](#ref-shannon1948)\] and took various effete\[[2](#ref-elman1990)\] forms\[[3](#ref-hochreiter1997),[4](#ref-sundermeyer2012)\] until the 2010s, when the idea of attention\[[5](#ref-bahdanau2014)\], used alone, led to the invention of the encoder-decoder transformer\[[6](#ref-vaswani2017)\] at Google. It was further refined into the modern decoder-only autoregressive transformer that formed GPT-2\[[7](#ref-radford2019)\] at OpenAI.

Since then, model architecture has mostly taken a back seat, and the story of language model training has been a story of training objectives, data, and scale — starting with small models trained on slop via imitation learning and ending with large models trained on carefully curated IL pretraining datasets and in curated RL post-training environments.

### Imitation Learning via Scaling on Internet Slop (2019 to 2023)

From GPT-2 to GPT-3\[[8](#ref-brown2020)\] and beyond\[[9](#ref-smith2022),[10](#ref-du2021),[11](#ref-chowdhery2022)\], researchers scaled the GPT model architecture and simply trained it on more data scraped off the internet while keeping the “next-token prediction” objective (softmax cross-entropy loss) the same. This worked because, after deduplication, (almost) every new webpage crawled contained some level of novelty, from new forms of typos to new semantic information about the world, so the model did not collapse into pure memorization. Crawling the web was therefore a Novelty Pump [^1] to constantly onboard novelty to model training. This is why, in 2024, Ilya referred to web scrapes as the “fossil fuel” of model training\[[12](#ref-sutskever2024)\].

### Designing and Scaling the Imitation Curriculum (2023 to 2024)

However, the web is not great training data; most text data scraped from the web is high-entropy garbage like boilerplate, menus, error messages, or other slop. Common Crawl\[[13](#ref-commoncrawl),[14](#ref-raffel2020)\] was 6.1 TB on disk; removing repeated three-sentence passages, cookie notices, placeholders, and other material brought C4\[[14](#ref-raffel2020)\] down to 750 GB.

In addition to further model scaling, labs also started designing homebrewed curricula — start with C4\[[14](#ref-raffel2020)\], The Pile\[[15](#ref-gao2020)\], or other text corpora\[[16](#ref-eldan2023)\] to give the model language understanding, and then train on high-quality chat\[[17](#ref-zhou2023lima)\] or code data\[[18](#ref-nijkamp2022)\] to elicit better final behavior. This evolved into the concept of “pretraining” versus “post-training”; pretraining curricula gave the model general understanding, and post-training refined the model to be capable in the target domain\[[19](#ref-wei2021),[20](#ref-zelikman2022)\].

Much of this high-quality post-training data was purchased from data companies like Scale AI and Surge, which were effectively low-wage labor management firms, using English-educated humans to generate “expert” traces. Scaling these human data generators and data QA became the critical bottleneck to scaling this approach.

### Beyond Imitation Learning and into Reinforcement Learning (2024 to Present)

ChatGPT, which launched on November 30, 2022, was a chat model that went viral because it was a computer you could talk to like a human. However, this model and others like it were riddled with issues stemming from their imitation learning objective.

Next-token prediction encourages models to be confidently wrong — when the model doesn’t know an answer, instead of equivocating, it’s incentivized to emit a confident guess (“hallucinate”) because a confident guess often matches more of the correct answer’s structure than equivocation does and thus has a lower expected loss. Similarly, because imitation learning is strictly observational, these models don’t have any forcing function to learn correct models of causality (“causal confusion”)\[[21](#ref-dehaan2019)\]. Chat models would give wrong answers in a prior turn, and, because chat training taught them to rely on prior statements when making follow-up statements, they would use their own wrong answers as (circular!) evidence that the false statement must be correct\[[22](#ref-ortega2021)\], resulting in rather frustrating conversations.

Reinforcement Learning (RL) operates over rollouts rather than single tokens — the model is given space to “think” by generating tokens in a scratchpad, thereby allowing it to perform multi-step search and logical inference in text before being scored based on its answer\[[23](#ref-deepseek2025r1),[24](#ref-liu2025drgrpo)\]. When trained on problems that require logical inference and search (e.g., math and coding), the models learn to be calibrated rather than confidently wrong, and they learn to be highly reliable at arithmetic and other operations. This improvement is not driven by exact supervision (e.g., reading the chain of thought and critiquing it). It is driven by outcome-based natural selection. A model that confidently asserts something it does not know to be true and then is unable to correct course will score far worse on these RL tasks than a model that has more epistemic humility and is better able to invalidate prior false assertions. By spending lots of time training in these RL environments, models mostly eliminate causal confusion and hallucination behaviors seen in pure imitation models; today, the majority of training compute is spent inside RL environments\[[25](#ref-aj2026rl)\].

## The LLM-shaped Bitter Lesson also applies to Robot Learning

Robot Learning is falling into the transformer hole, just like Language. GPT-6 Astra was the first publicly released VLM pretrained on both human egocentric and teleop data prediction problems, resulting in its ability to zero-shot control robots on basic tasks\[[26](#ref-robocurve2026astra)\], a step function in capabilities over prior-generation VLMs.

### Robot Learning Today

Today, Robot Learning is somewhere between the Internet Slop and Imitation Curriculum stages of LLMs. But it’s not an exact match — we are science rich and data poor.

We learned from LLMs. We know how important scale is. We know how important data quality is, but everyone is still figuring out what “data quality” means\[[27](#ref-zhang2026)\]. We do not have the fossil fuel of the internet to bootstrap pretraining [^2].

Consequently, Robot Learning Labs today are trying to scale imitation learning pretraining despite the data bottleneck. In parallel, they’re developing in-house pretraining curricula and imitation post-training recipes built on DAgger [^3]. As we saw with LLMs, this recipe of IL pretraining followed by supervised fine-tuning alone will not be enough to get general, flexible, highly performant models.

Researchers have One Last Job.

### The Last Research Agenda

The Last Research Agenda is figuring out how to get RL to work for robotics. Like LLMs trained with imitation learning, robot models today have problems with reliability, and it’s prima facie untenable for humans to DAgger the model for every new task to hit quality and reliability metrics. *I have a high degree of confidence that the winning approach will be Real to (Traditional) Sim to Real.*

#### Background: What makes RL hard, and how do LLMs sidestep it?

First, some formalism for RL: a policy $\pi$ is a mapping from a state ![s](https://vedder.io/img/compiled/latex/625272398b2c66933c09.svg "s") to an action ![a](https://vedder.io/img/compiled/latex/6834abdf49ff19323a97.svg "a"), written $\pi(s) \rightarrow a$. We want to improve $\pi$ so that it gets better at a task in a given environment. To make this concrete, imagine we are training an LLM to do math: $\pi$ is the LLM, and ![s_{start}](https://vedder.io/img/compiled/latex/e71ca6a73bd0890a01f8.svg "s_{start}") contains the system prompt plus task instructions, as well as the state of the simulator such as a PDF on disk that contains a textbook on a relevant subfield of math that the model must read. The LLM policy $\pi(s_{start})$ predicts an action ![a_1](https://vedder.io/img/compiled/latex/4bd67d458b89b5dc67f4.svg "a_1") (a token), and that token is then added to its context inside ![s_{start}](https://vedder.io/img/compiled/latex/e71ca6a73bd0890a01f8.svg "s_{start}"), creating ![s_1](https://vedder.io/img/compiled/latex/744245d4bc20210d1f93.svg "s_1"); the policy then uses $\pi(s_1)$ to generate ![a_2](https://vedder.io/img/compiled/latex/6eeb96257ed13601bf92.svg "a_2"), and this process repeats until it hits its token limit or closes its answer block.

This is a math problem, and the answer is deterministically verifiable — it’s either correct (and gets a reward of 1) or wrong (and gets a reward of 0). Given predicted actions $(a_1, a_2, \ldots, a_n)$ and visited states $(s_1, s_2, \ldots, s_n)$, RL’s job is to decide how to update $\pi$ so it doubles down on “the good stuff” and avoids “the bad stuff.” This presents two challenges:

1. Exploration — If $\pi$ never produces a successful trajectory and just gets 0s forever, how is RL supposed to teach $\pi$ anything useful?
2. Credit Assignment — Given a successful trajectory, what exactly was good about it?

Frontier LLM RL approaches sidestep both of these questions.

##### Exploration

Normally, if you are getting all 0s, the RL algorithm needs to (figure out how to) explore until it starts seeing some 1s, giving it a learning signal it can use to improve.

LLM stacks avoid needing to bootstrap exploration with two human-provided tricks:

1. human “pre-posttraining” via a small amount of human-supervised fine-tuning to teach the model the basics of the task and get a nonzero success rate across repeated rollouts from ![s_{start}](https://vedder.io/img/compiled/latex/e71ca6a73bd0890a01f8.svg "s_{start}")
2. human curriculum design in which the difficulty of the RL environment is tuned so that $\pi$ can already succeed at the task a small percentage of the time

##### Credit Assignment

These RL stacks avoid adjudicating which actions in $(a_1, a_2, \ldots, a_n)$ were good or bad (as a critic commonly does in actor-critic methods) by instead giving up entirely and just reinforcing the entire trajectory via Dr GRPO\[[24](#ref-liu2025drgrpo)\].

With enough samples of mixed success from ![s_{start}](https://vedder.io/img/compiled/latex/e71ca6a73bd0890a01f8.svg "s_{start}"), equally rewarding every action $a \in (a_1, a_2, \ldots, a_n)$ in a successful rollout and equally punishing every action $a' \in (a'_1, a'_2, \ldots, a'_n)$ in an unsuccessful rollout will, in expectation, lead to good actions (and good strategies) being upweighted and bad actions (and strategies) being downweighted. These mixed-success rollouts are then bundled together in a batch to compute *batch advantage* (how good strategies are relative to each other) in order to compute the needed update for $\pi$.

#### Why can’t we copy and paste LLM labs’ Dr GRPO playbook into robotics?

Dr GRPO is extraordinarily sample-inefficient. Frontier post-training stacks will perform tens of rollouts per batch, each tens of thousands of actions long, in order to compute the batch advantage needed to perform a single gradient step on $\pi$ \[[28](#ref-harvey2026openweight),[29](#ref-wang2026qwengyre),[30](#ref-xiaomi2026mimo),[31](#ref-nvidia2026nemotronbolt),[32](#ref-kimik32026)\]. The number of parallel rollouts is very important, as scale is needed to reduce variance in the gradient update for $\pi$; a 1-0 reward is an incredibly noisy, low-information signal because each rollout gives you only a single bit of information to be smeared across thousands of tokens.

### The options for RL for Robots

There are three options to get RL working for robotics:

- RL in the Real World
- RL in a Learned Sim
- RL in a Traditional Sim

#### RL in the Real World

RL in the real world requires highly sample-efficient learning [^4] — GRPO-style batch advantage is untenable because, even if we ignore physical-world staffing requirements [^5], it’s almost impossible to (re)set the world to the exact same starting state before each rollout for non-trivial tasks.

This motivates methods based on credit assignment (e.g., ![Q](https://vedder.io/img/compiled/latex/bcfeadbb25d369bf79d6.svg "Q") -learning, actor-critic methods) that take the sparse learning signal of a single rollout and try to intelligently densify it. Methods based on credit assignment show improvement for short-horizon, well-scoped tasks\[[33](#ref-xu2026rlt),[34](#ref-lei2026rl100),[35](#ref-luo2025hilserl),[36](#ref-ankile2026resfit)\] (with, of course, lots of hand-tuning of hyperparameters), but the credit assignment problem is far easier in the short-horizon setting: it’s taking the 1 bit of information (1-0 reward) and smearing it across a small unit of time (no more than a few seconds); as the time horizon grows, the number of bits per unit time decreases in inverse proportion to the horizon.

Having worked on this problem personally, I don’t think there’s a hidden problem formulation or engineering arbitrage opportunity to get us extremely strong ![Q](https://vedder.io/img/compiled/latex/bcfeadbb25d369bf79d6.svg "Q") functions, ![V](https://vedder.io/img/compiled/latex/d548db6d9f6dad192468.svg "V") functions, or some other formulation using real-world data. The kicker is, if we did, we’d probably just directly train that credit assignment model to be a good policy rather than extract the policy in a roundabout way. Imagine you had a weak policy $\pi$ and a strong critic ![V](https://vedder.io/img/compiled/latex/d548db6d9f6dad192468.svg "V") that can meaningfully improve $\pi$ by criticizing its actions; my experience has been that a ![V](https://vedder.io/img/compiled/latex/d548db6d9f6dad192468.svg "V") strong enough to criticize $\pi$ well could instead have been trained to just be the policy $\pi_V$, and then ![V](https://vedder.io/img/compiled/latex/d548db6d9f6dad192468.svg "V") would have no edge in critiquing the actions of $\pi_V$, leaving no further opportunity for improvement.

#### RL in a Learned Sim

A simulator of any kind enables us to forgo worries about sample efficiency and return to using Dr GRPO for the learning algorithm. New challenges emerge instead:

- the quality of the internal physics model of the learned sim
- the sim-to-real gap of policies trained in the learned sim

These learned sims are often action-conditioned video generation models with very high visual fidelity but very poor physics models. The poor physics is a consequence of the imitation learning objective and its training data. The world model ![W](https://vedder.io/img/compiled/latex/e64fb112019520eb6457.svg "W") learns $W(s, a) \rightarrow s'$ from demonstrations that provide ![s](https://vedder.io/img/compiled/latex/625272398b2c66933c09.svg "s"), ![a](https://vedder.io/img/compiled/latex/6834abdf49ff19323a97.svg "a"), and ![s'](https://vedder.io/img/compiled/latex/a0bd4f979b8f657ddc33.svg "s'"). There is a strong bias in the data distribution for this objective.

Often these models are (pre)trained on egocentric data collected from humans, which introduces enormous distributional bias into the models, resulting in non-causal physics. As a concrete example, when an adult human reaches for an object, they almost always succeed in picking it up. Rather than learning a nuanced, causal model of physics, video models learn a much easier, simpler rule: when a hand reaches towards an object with clear intent, something magic happens and the object ends up in the hand.

You can see this in a rollout of 1X’s world model — before the hand even touches the bag, the handles start moving towards the hand. The model does not understand physics, but it does understand that the handle will almost certainly end up in the hand’s grasp and that it should gin up a way for it to get there.

![First-person view of two robot hands opening a bag in the 1X world model.](https://vedder.io/img/static/end_of_robot_learning/1x-bag.gif)

A first-person rollout of the 1X world model opening a bag. Note how the handles jump into the hands of the robot before the robot touches the bag. Source: 1X’s world model demo (Two-Handed).

I do not think this is easily solvable by intentionally collecting a small amount of failure data; put months of collection effort into accumulating these failure examples to train its model, and the effort did not improve performance. Similarly, recently shut down its “video model as a world model” effort and moved many of its researchers into for similar reasons.

#### RL in a Traditional Sim

Traditional sim ensures that we have a causal model of physics (assuming it’s programmed correctly), but it presents a number of challenges of its own:

- contact modeling (e.g., hard vs. spring contacts)
- object modeling (e.g., soft- and hard-body modeling)
- visual fidelity
- environment engineering

These tradeoffs are what caused the sim-to-real gap — policies trained in sim perform perfectly and fail badly when run on real robots. Enormous human effort has gone into engineering simulators, policy representations, and rewards in order to get visionless\[[37](#ref-tan2018),[38](#ref-lee2020quadrupedal),[39](#ref-kumar2021rma),[40](#ref-siekmann2021stairs),[41](#ref-radosavovic2024humanoid),[42](#ref-he2025asap)\] (or vision-lite\[[43](#ref-miki2022),[44](#ref-rudin2022advanced),[45](#ref-heyrman2026watch)\]) policies to perform legged walking and acrobatics, but visuomotor policies transferred directly from sim to real appear to be beyond reach.

But the most cutting criticism by ML researchers is that traditional sim is *anti-Bitter Lesson* — it does not improve with more data and more compute. Historically, progress depended entirely on *human effort and ingenuity*; humans had to tweak the code, design the environment, etc. The other two approaches (learning in the real world and learning in a learned sim) were learning-based and felt more scalable.

#### The Bull Case for Traditional Sim

Traditional Sim is no longer anti-Bitter Lesson; we now have superhuman coding agent swarms that can prove novel math results, and it stands to reason that a swarm of coding agents ought to be able to autonomously improve the sim codebase to address the above issues without requiring human labor for every tweak and improvement.

The details of the coding agents still need to be worked out. Perhaps, despite the recent leap in 3D modeling abilities, they still need better physical intuition. Perhaps they need a special harness with real-world demonstrations as references. Perhaps they will need the ability to run tests in the real world. But there’s public evidence this is working at Google [^6] and evidence it’s being worked on at and .

Similarly, I expect stronger pretraining will make policies inherently more resistant to the sim-to-real gap. Early evidence indicates that stronger base policies trained on both sim and real data reduce the sim-to-real gap when trained in sim and transferred to the real world\[[46](#ref-torne2024),[47](#ref-maddukuri2025)\].

## Conclusions and Takeaways

This is phenomenal news for the general public. We are surely going to have commoditized, high-quality robot models available in the next few years, and that is going to power a Cambrian explosion of intelligent physical systems everywhere. Americans are going to have a strong, flexible, cheap domestic industrial base, access to cheaper, higher-quality goods and services, access to white-glove eldercare for our aging population, and cheap, highly effective L4 autonomous driving offerings.

The title of this post was a riff on Francis Fukuyama’s 1992 book [*The End of History and the Last Man*](https://en.wikipedia.org/wiki/The_End_of_History_and_the_Last_Man). In some sense, I too am predicting the End of History [^7] — we scale up VLMs [^8], figure out how to RL them, and ride off into the sunset. Plenty of other challenges remain, but by that point, it’s likely that RSI will handle the intelligence issues, and the frontier challenges that require humans will be “meat space” work that involve physical or social interactions.

For a while, I’ve had the sense that robotics researchers have a shelf life. However, it was only with the current generation of models that I could clearly see the The End of Robot Learning and The Last Research Agenda.

### FAQ

#### Aren’t Frontier VLMs too slow to perform reactive tasks?

Waymo trains large offline models too big and slow to run on the car and then distills them down into smaller models that fit on the car. We’ve seen progress in this vein in LLMs; 8-billion-parameter models have become significantly better over the last few years in large part due to the ability to distill them from stronger teacher models. Distillation, combined with strong inference accelerators, will likely eliminate this concern.

#### Aren’t fast sims and contact-rich sims mutually exclusive?

Even if we ignore the computational performance gains possible from coding agent optimization, the world has gigawatts of compute being brought online every year for the foreseeable future; you have to do your own math on value creation and value capture, but we literally could just scale up.

#### What about all the work on “causality” in World Models?

There’s a lot of naming collision around “causality” in world models. For example, Aether and Rhoda both discuss “causality” in the context of their work.

Rhoda is “causal”\[[48](#ref-rhoda2026dva)\] in that it generates the video with temporal autoregression, and then uses the video to generate the actions via an IDM – prior frames *cause* future frames because of temporal autoregression, and video *causes* the actions. A non causal formulation would be something like DreamZero\[[49](#ref-ye2026dreamzero)\] that predicts video from Head A and actions from Head B, where the video from A could depict movement unrelated to the actions from B.

Aether’s CD-LAM\[[50](#ref-wei2026cdlam)\] is “causal” in that it’s focused on getting the model to generate video that more faithfully executes the actions given to the model – naively if you tell the model to make a video of the robot doing X rare trajectory but it commonly instead follows Y common trajectory at that state, the video model will instead generate a video of the robot doing Y.

Neither address the issues with underlying physics models learning poor causal models of physics.

#### What about \<insert architecture of the month> that totally terramogs VLAs?

As long as a model has the ability to reasonably represent motion and visual memory [^10], I do not think the architectural details matter. MEM\[[52](#ref-torne2026mem)\] proposes a surgically modified SigLIP vision tower architecture that can encode multiple temporal image frames into the same number of visual tokens it uses for a single image, imbuing the model with the ability to encode short-horizon visual history. I don’t think this is the final form for all models, but as VLMs get native video input understanding (e.g., frontier models today visually tile frames from input videos), the need for further architectural hacks disappears.

#### What about touch?

If / when touch hardware stops sucking and we’re able to reliably collect data without constant recalibration or degradation issues, we can start by encoding it as an image and processes it with existing VLM encoders. I think it’s more likely that we get arms with good enough (quasi)direct drive actuators that we can just encode current as a proxy for contact force.

#### Who’s gonna win the model race?

I don’t know. While there’s a clear leader in general capabilities today [^11], we’re in the very early innings, and it’s too early to call. In the fullness of time, there won’t be a monopoly winner.

## References

[^1]: I introduced the concept of a Novelty Pump in my blogpost [*Cargo Cults, Data Flywheels, and Novelty Pumps*](https://vedder.io/misc/novelty_pump.html). Yes, I’m citing myself. [Russ Tedrake discussed it explicitly in his CoRL keynote this year](https://www.youtube.com/live/uPXoJm-L3YY?si=iaHkoE6K1L47oTm-&t=27989), so it’s canon 😤

[^2]: Almost all YouTube videos are talking heads and thus useless for robotics model training, hence why demand for egocentric data inflected in February 2026.

[^3]: You can safely bet the farm that, today, everyone’s posttraining secret sauce is running a DAgger sweatshop; don’t be fooled by larping online or in pitches. DAgger with well trained operators really works and currently nothing else does.

[^4]: Labs have yet to crack this for language RL. SSI and Flapping Airplanes were founded on the premise of searching for new, more sample-efficient learning approaches. Flapping Airplanes has since pivoted to inference monokernels or whatever.

[^5]: RLT\[[33](#ref-xu2026rlt)\] highlights some experiments in which policies learned from only 15 minutes of data, but it took 2 hours to actually collect that data due to resets and downtime.

[^6]: The Gemini team discussed transferring cornhole from sim to real on an Apptronik robot in [this blog post](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) using an environment setup and tuned by their latest Gemini models.

[^7]: Fukuyama’s book was based on his essay *“The End of History?”*, written a few months prior to the fall of the Berlin Wall. In both the essay and the book, Fukuyama proclaimed that all the big questions were settled — fascism and communism were defeated, and Western liberalism with free-market capitalism is the final form of human governance in the Hegelian dialectical evolution of history. He has since recanted this proclamation of inevitability. Time will tell if I too must recant.

[^8]: Or whatever omnimodel you want; see the FAQ.

[^9]: Thank you to Andrew Kang for the question!

[^10]: Admittedly, one of the bigger surprises of my [PhD thesis work on Scene Flow](https://vedder.io/overview_of_my_phd.html) was how much performance depended on selecting a reasonable architecture\[[51](#ref-kim2025flow4d)\]

[^11]: Physical Intelligence
