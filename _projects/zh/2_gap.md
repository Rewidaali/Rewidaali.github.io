---
layout: page
permalink: /projects/gap/
title: GAP
description: "让任意已训练策略实现零样本空间泛化的后处理几何包装器"
img: assets/img/projects/gap.jpg
importance: 2
category: research
lang: zh
---

**让训练好的策略在从未训练过的位置上工作，无需重新训练。**

当物体移出训练分布时，ACT、Diffusion Policy 等视觉运动策略往往会失败。
GAP 在推理阶段包装任意已训练的策略：将当前观测映射到策略的训练坐标系，
再将预测的动作映射回真实场景。

- 支持目标物体的**平移、旋转和等比缩放**。
- **无需重新训练、无需新的示教、无需改动相机。**
- 基于 DMP 的加性修正可处理以视觉为主导的失败情况。
- 与策略无关：已在 ACT 和 Diffusion Policy 上验证。

**验证：** 在 UR3e 上进行真实机器人的盒子包装和轴孔装配实验，
在**物体动态移动的情况下 5 次全部成功**。

该研究在 ANR-JST 边缘 AI 中期联合研讨会（日法 ASTERIX 项目，2026 年）上获得**最佳海报奖**。

**技术栈：** Python, PyTorch, SE(3) 变换, 正/逆运动学, 动态运动基元 (DMP), UR3e
