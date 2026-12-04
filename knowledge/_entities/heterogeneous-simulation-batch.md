---
title: "异构仿真批次与填充"
type: entity
date_created: 2026-12-04
last_updated: 2026-12-04
aliases:
  - "Heterogeneous Batch"
  - "Padding"
  - "异构任务批次"
  - "异构环境"
  - "填充"
sources:
  - raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md
  - raw/robotics-embodied-ai/documents/SRC-robotics-826-steel-solver-official-documentation.md
tags: [entity/technical-term, simulation, industry/robotics-embodied-ai]
status: active
---

# 异构仿真批次与填充

## 术语解释

将不同机器人、约束数或接触量的环境放入同一批次。按最大规模对齐会在较小实例中产生空位或额外工作。

## 在文章中的用法

Steel 按环境独立安排工作。分桶、按需分配或独立调度可减少无效填充，收益取决于场景分布。

## 来源

- [SRC-robotics-811](../../raw/robotics-embodied-ai/documents/SRC-robotics-811-source.md) 第 262–269 行 · [SRC-robotics-826](../../raw/robotics-embodied-ai/documents/SRC-robotics-826-steel-solver-official-documentation.md)

## 关联连接

- [[_entities/parallel-simulation|大规模并行仿真]]
- [[_entities/steel-solver|Steel｜Newton 的关节刚体求解器]]
- [[_entities/simulation-throughput|仿真吞吐量与帧率]]
- [[robotics-embodied-ai/robot-simulation-glossary|机器人仿真术语索引]]
