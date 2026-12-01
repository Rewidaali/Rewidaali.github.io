---
layout: page
permalink: /projects/start/
title: START
description: "面向长时程柔性物体操作的子任务感知机器人 Transformer"
img: assets/img/projects/start.jpg
importance: 1
category: research
related_publications: true
lang: zh
---

**在真实 UR3e 上实现自主礼品包装的分层机器人学习。**

用纸包装盒子是一项长时程、接触丰富且涉及柔性材料的任务。START 将问题分为三层：

1. **大语言模型任务规划**（GPT-4o）生成阶段序列。
2. **阶段条件模仿学习**（ACT Transformer）根据视觉信息执行每个阶段。
3. **残差强化学习**（SAC）结合力/力矩反馈在线修正接触力。

**真实机器人实验结果**

| 指标 | 结果 |
|---|---|
| 总体成功率 | 150 次试验中 **97.3%** |
| 泛化（3 种材料、2 种形状、3 种尺寸） | 90 次试验中 **85.6%** |
| 语言条件 ACT 基线 | 20 次试验中 85% |

**技术栈：** Python, PyTorch, ACT, SAC, GPT-4o, 力/力矩控制, ROS, UR3e

[项目主页](https://startwrap.github.io/)

相关论文：{% cite ali2026wraptase ali2025si %}
