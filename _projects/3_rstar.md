---
layout: page
permalink: /projects/rstar/
title: RSTAR
description: Robotic workcell synthesis from natural language with multi-agent LLMs
img: assets/img/projects/rstar.jpg
importance: 3
category: research
lang: en
---

**From a sentence to a working robot cell.**

RSTAR turns a natural-language task description into a robotic workcell
layout. Reusable agents select equipment, plan the task and position the
robot, then repair the layout automatically when constraints fail.

| Metric | Before | RSTAR |
|---|---|---|
| Task classification | 7/30 | **25/30** |
| Layout refinement time | 210.1 s | **25.8 s** (-87.7%) |

**Stack:** Python, LLMs, multi-agent systems, NSGA-II, particle swarm optimization, CAD-based layout.

[Project page](https://rewidaali.github.io/RSTAR/)
