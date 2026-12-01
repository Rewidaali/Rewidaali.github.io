---
layout: page
permalink: /projects/actgraph/
title: ActGraph
description: "从人类操作视频中提取语义场景图与动作"
img: assets/img/projects/actgraph.jpg
importance: 4
category: research
lang: zh
---

**理解人做了什么，让机器人也能做到。**

ActGraph 是一个感知流程，可从人类操作物体的视频中提取语义场景图和具体的动作序列。

- 场景图逐帧描述物体、双手及其相互关系。
- 图注意力网络对双手动作进行分类。
- 条件图编辑器将双手示教转换为单臂 Franka FR3 可执行的形式。
- 使用基于规则的教师进行弱监督训练。

**技术栈：** Python, PyTorch, 图神经网络, 计算机视觉, Franka FR3

[代码](https://github.com/Rewidaali/Actgraph)
