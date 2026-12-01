---
layout: page
permalink: /projects/rstar/
title: RSTAR
description: "멀티 에이전트 LLM을 활용한 자연어 기반 로봇 작업 셀 설계"
img: assets/img/projects/rstar.jpg
importance: 3
category: research
lang: ko
---

**한 문장에서 작동하는 로봇 셀까지.**

RSTAR는 자연어로 된 작업 설명을 로봇 작업 셀 레이아웃으로 바꿉니다.
재사용 가능한 에이전트가 장비를 선정하고, 작업을 계획하고, 로봇을 배치하며,
제약 조건을 만족하지 못하면 레이아웃을 자동으로 수정합니다.

| 지표 | 기존 | RSTAR |
|---|---|---|
| 작업 분류 | 7/30 | **25/30** |
| 레이아웃 조정 시간 | 210.1초 | **25.8초** (-87.7%) |

**기술 스택:** Python, LLM, 멀티 에이전트 시스템, NSGA-II, 입자 군집 최적화, CAD 기반 레이아웃

[프로젝트 페이지](https://rewidaali.github.io/RSTAR/)
