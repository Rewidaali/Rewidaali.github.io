---
layout: page
permalink: /projects/rstar/
title: RSTAR
description: "基于多智能体大语言模型、由自然语言生成机器人工作单元"
img: assets/img/projects/rstar.jpg
importance: 3
category: research
lang: zh
---

**从一句话到一个可运行的机器人工作单元。**

RSTAR 将自然语言的任务描述转化为机器人工作单元布局。
可复用的智能体负责选择设备、规划任务和布置机器人，并在约束不满足时自动修复布局。

| 指标 | 改进前 | RSTAR |
|---|---|---|
| 任务分类 | 7/30 | **25/30** |
| 布局优化时间 | 210.1 秒 | **25.8 秒**（-87.7%） |

**技术栈：** Python, 大语言模型, 多智能体系统, NSGA-II, 粒子群优化, 基于 CAD 的布局

[项目主页](https://rewidaali.github.io/RSTAR/)
