---
layout: page
permalink: /projects/gap/
title: GAP
description: Post-hoc geometric wrapper for zero-shot spatial generalization of any trained policy
img: assets/img/projects/gap.jpg
importance: 2
category: research
lang: en
---

**Make a trained policy work where it was never trained, without retraining.**

Visuomotor policies such as ACT and Diffusion Policy fail when an object moves
outside the training distribution. GAP wraps any trained policy at inference
time. It maps the current observation into the policy's training frame and
maps the predicted actions back to the real scene.

- Handles **translation, rotation and isotropic scaling** of the target object.
- **No retraining, no new demonstrations, no camera changes.**
- A DMP-based additive correction handles vision-dominant failure cases.
- Policy-agnostic: tested with ACT and Diffusion Policy.

**Validation:** real-robot box wrapping and peg-in-hole on a UR3e,
including **5/5 successes under dynamic object movement**.

This work received the **Best Poster Award** at the ANR-JST Edge AI Mid-term
Joint Workshop (Japan-France ASTERIX project, 2026).

**Stack:** Python, PyTorch, SE(3) transforms, FK/IK, Dynamic Movement Primitives, UR3e.
