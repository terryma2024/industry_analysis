---
source_id: "SRC-robotics-806"
title: "Do You Know Where Your Camera Is? View-Invariant Policy Learning with Camera Conditioning"
source_type: "research_project"
publisher: "Robot Intelligence through Perception Lab / paper authors"
source_date: "2026"
url: "https://ripl.github.io/know_your_camera/"
evidence_grade: "S"
capture_method: "defuddle"
captured_at: "2026-12-01T07:06:54+00:00"
tags:
  - raw/source
  - source-type/research-project
  - evidence/s
aliases:
  - SRC-robotics-806
---
# Do You Know Where Your Camera Is? View-Invariant Policy Learning with Camera Conditioning

We explicitly condition behavior-cloning policies on camera geometry by encoding each pixel as a Plücker ray.

## Key Findings

- **Camera conditioning consistently helps:** Per-pixel Plücker ray maps improve ACT, Diffusion Policy, and SmolVLA across simulated and real-world tasks.
- **Randomization removes pose shortcuts:** Static simulated environments can leak camera pose through background cues; randomizing appearance removes this shortcut, so explicit camera-pose conditioning helps more.
- **Cropping is crucial:** Applying random cropping jointly to images and Plücker gives significant boosts.
- **Action space matters:** Delta end-effector pose performs best; nonetheless, camera conditioning helps across all action spaces.

![Main results table](https://ripl.github.io/know_your_camera/figures/main_table.png)

Main results (simulated tasks)

![Effect of cropping on performance](https://ripl.github.io/know_your_camera/figures/cropping_plot.png)

Cropping improves success

![Action space comparison](https://ripl.github.io/know_your_camera/figures/action_space_plot.png)

Action space ablation

![Fixed vs randomized comparison](https://ripl.github.io/know_your_camera/figures/fixed_vs_rand_plot.png)

Fixed vs. randomized settings

## Method

We explicitly condition imitation learning policies on camera geometry using per-pixel Plücker ray embeddings. Given camera intrinsics and extrinsics, each pixel is mapped to a 6D ray representation that is concatenated with image features.

- **With pretrained encoders**: encode the Plücker map with a small CNN to the image-latent dimension, then concatenate channel-wise.
- **Without pretrained encoders**: concatenate the image with the Plücker map channel-wise.

![Architecture (no pretraining)](https://ripl.github.io/know_your_camera/figures/arch_2.png)

No pretraining: input concatenation

![Architecture (pretrained)](https://ripl.github.io/know_your_camera/figures/arch_1.png)

Pretrained encoder: encode rays, late fuse

## Benchmarks

- Six tasks across two simulated environments
- Paired fixed vs randomized variants

Top: fixed | Bottom: randomized

![Lift fixed](https://ripl.github.io/know_your_camera/figures/env/lift_fixed.png)

Lift

![Pick Place Can (fixed)](https://ripl.github.io/know_your_camera/figures/env/can_fixed.png)

Pick Place Can

![Assembly Square (fixed)](https://ripl.github.io/know_your_camera/figures/env/square_fixed.png)

Assembly Square

![Push fixed](https://ripl.github.io/know_your_camera/figures/env/push_fixed.png)

Push

![Lift Upright (fixed)](https://ripl.github.io/know_your_camera/figures/env/liftupright_fixed.png)

Lift Upright

![Roll Ball (fixed)](https://ripl.github.io/know_your_camera/figures/env/roll_fixed.png)

Roll Ball

![Lift (randomized)](https://ripl.github.io/know_your_camera/figures/env/lift_rand.png)

Lift

![Pick Place Can (randomized)](https://ripl.github.io/know_your_camera/figures/env/can_rand.png)

Pick Place Can

![Assembly Square (randomized)](https://ripl.github.io/know_your_camera/figures/env/square_rand.png)

Assembly Square

![Push (randomized)](https://ripl.github.io/know_your_camera/figures/env/push_rand.png)

Push

![Lift Upright (randomized)](https://ripl.github.io/know_your_camera/figures/env/lift_upright_rand.png)

Lift Upright

![Roll Ball (randomized)](https://ripl.github.io/know_your_camera/figures/env/roll_rand.png)

Roll Ball

## Real-World Experiments

- UR5 robot; three movable third‑person cameras
- Tasks: Pick Place, Plate Insertion, Hang Mug
- Success counts across randomized camera poses

![Pick Place task](https://ripl.github.io/know_your_camera/figures/pick.png)

Pick Place

![Plate Insertion task](https://ripl.github.io/know_your_camera/figures/plate.png)

Plate Insertion

![Hang Mug task](https://ripl.github.io/know_your_camera/figures/hang.png)

Hang Mug

![Success counts across settings](https://ripl.github.io/know_your_camera/figures/real_robot_plot.png)

Success counts (per setting)

## Plücker Snippet

To add camera conditioning to your policy, you can use the following minimalist snippet to get Plücker raymap from intrinsics and extrinsics. (It assumes OpenCV convention i.e. image origin at top-left, +z is forward.)

```
import torch

def get_plucker_raymap(K, c2w, height, width):
    """intrinsics (3,3), cam2world (4,4), height int, width int"""
    vv, uu = torch.meshgrid(
        torch.arange(height, device=K.device, dtype=K.dtype) + 0.5,
        torch.arange(width, device=K.device, dtype=K.dtype) + 0.5,
        indexing="ij",
    )
    rays = torch.stack([uu, vv, torch.ones_like(uu)], dim=-1)
    d_world = torch.nn.functional.normalize(
        (rays @ torch.linalg.inv(K).T) @ c2w[:3, :3].T,
        dim=-1,
        eps=1e-9,
    )
    o = c2w[:3, 3].view(1, 1, 3)
    m = torch.cross(o, d_world, dim=-1)
    return torch.cat([d_world, m], dim=-1)
```

## BibTeX

```
@inproceedings{jiang2026knowyourcamera,
  title     = {Do You Know Where Your Camera Is? {V}iew-Invariant Policy Learning with Camera Conditioning},
  author    = {Tianchong Jiang and Jingtian Ji and Xiangshan Tan and Jiading Fang and Anand Bhattad and Vitor Guizilini and Matthew R. Walter},
  booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
  year      = {2026},
}
```
