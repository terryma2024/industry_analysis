---
source_id: "SRC-robotics-826"
title: "Steel Solver Official Documentation"
source_type: "project_documentation"
publisher: "Skild AI / Steel"
source_date: "待验证"
url: "https://steel.skild.ai/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-04T01:35:58+00:00"
tags:
  - raw/source
  - source-type/project-documentation
  - evidence/s
aliases:
  - SRC-robotics-826
---
# Steel Solver Official Documentation

Steel (Scalable Throughput-optimized Engine for Embodied Learning) is a GPU solver for articulated robots and rigid bodies in Newton. Robots in joint coordinates, contacts and constraints in a matrix-free projected Gauss-Seidel sweep, and every world of a batch scheduled on its own.

[Start](https://steel.skild.ai/start/overview/) What Steel is for, which Newton build has which feature, installation and a first simulation.

[Steel on Metal](https://steel.skild.ai/start/steel-on-metal/) Steel's articulation solver for Macs with Apple silicon, with Swift and Python APIs, and what it supports next to Newton's Steel.

[Tutorials](https://steel.skild.ai/tutorials/) One short script per feature, each with a 3D replay of a GPU recording of that exact script.

[Concepts](https://steel.skild.ai/concepts/step-pipeline/) The step pipeline, the matrix-free sweep, friction patches, capacities, sleeping and determinism, with interactive demos.

[Guides](https://steel.skild.ai/guides/tuning/) Tuning, porting from PhysX, domain randomization, observables, coupling and troubleshooting.

[Agent workflows](https://steel.skild.ai/workflows/) Step-by-step procedures any coding agent or person can follow: tune a scene, debug an instability, validate a solver change, add an example, port from PhysX.

[Reference](https://steel.skild.ai/reference/options/) Every constructor option, steel: attribute, model input and method, generated from the solver's source.

[Changelog](https://steel.skild.ai/changelog/) Steel changes in Newton and on the integration branch, newest first.

## Examples

Scenes from the [examples shelf](https://steel.skild.ai/examples/), each run with its Steel preset: manipulation, contact-rich stacks, loop-closing linkages, cloth coupling and many worlds per GPU.

- ### Jenga
	Lift a loose block and add it to the top of the tower.
- ### Box turn
	Two arms pinch a box between their fingertips, flip it and turn it.
- ### Domino spiral
	Dominoes along a spiral, the first one tilted to start the chain.
- ### Card house
	Four levels of playing cards held up by friction alone.
- ### Hoberman sphere
	A Hoberman sphere of 120 bars and 240 hinges opens and closes from one driven hub.
- ### Robot panda hydro
	A Franka Panda picks and places with hydroelastic contacts and inverse kinematics.
- ### Basic urdf
	A quadruped articulation loaded from URDF.
- ### Franka shirt fold stack
	A Franka folds and stacks a T-shirt with two-way cloth coupling.

[See all 82 examples →](https://steel.skild.ai/examples/)

Steel lives in [Newton](https://github.com/newton-physics/newton). This site, its tutorials and the [examples](https://github.com/skild-ai/steel/tree/main/examples) are in [skild-ai/steel](https://github.com/skild-ai/steel); contributions are welcome, see [Contributing](https://steel.skild.ai/contributing/). Throughput benchmarks are in the [launch post](https://www.skild.ai/blogs/steel).

Steel docs and tutorials are licensed under Apache-2.0. [Third-party notices](https://steel.skild.ai/third-party-notices.txt). "Skild", "Skild AI" and the Skild logo are trademarks of Skild AI and are not licensed under Apache-2.0.
