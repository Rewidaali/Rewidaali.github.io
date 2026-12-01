---
layout: page
permalink: /projects/actgraph/
title: ActGraph
description: Semantic scene graphs and grounded actions from human manipulation videos
img: assets/img/projects/actgraph.jpg
importance: 4
category: research
lang: en
---

**Learning what a human did, so a robot can do it.**

ActGraph is a perception pipeline that extracts semantic scene graphs and
grounded action sequences from videos of humans manipulating objects.

- Scene graphs describe objects, hands and their relations frame by frame.
- A graph attention network classifies bimanual actions.
- A conditional graph editor adapts two-handed demonstrations to a
  single-arm Franka FR3.
- Trained with weak supervision from rule-based teachers.

**Stack:** Python, PyTorch, graph neural networks, computer vision, Franka FR3.

[Code](https://github.com/Rewidaali/Actgraph)
