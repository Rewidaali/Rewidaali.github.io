---
layout: page
permalink: /projects/start/
title: START
description: Subtask-aware robotic transformer for long-horizon deformable-object manipulation
img: assets/img/projects/start.jpg
importance: 1
category: research
related_publications: true
lang: en
---

**Hierarchical robot learning for autonomous gift wrapping on a real UR3e.**

Wrapping a box in paper is long-horizon, contact-rich and involves a
deformable material. START splits the problem into three layers:

1. **LLM task planning** (GPT-4o) produces the phase sequence.
2. **Phase-conditioned imitation learning** (ACT transformer) executes each phase from vision.
3. **Residual reinforcement learning** (SAC) with force/torque feedback corrects contact forces online.

**Results on the real robot**

| Metric | Result |
|---|---|
| Overall success | **97.3%** over 150 trials |
| Generalization (3 materials, 2 shapes, 3 sizes) | **85.6%** over 90 trials |
| Language-conditioned ACT baseline | 85% over 20 trials |

**Stack:** Python, PyTorch, ACT, SAC, GPT-4o, force/torque control, ROS, UR3e.

[Project page](https://startwrap.github.io/)

Related papers: {% cite ali2026wraptase ali2025si %}
