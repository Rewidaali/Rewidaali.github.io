---
layout: page
permalink: /projects/start/
title: START
description: "장기 변형 물체 매니퓰레이션을 위한 하위 과제 인식 로봇 트랜스포머"
img: assets/img/projects/start.jpg
importance: 1
category: research
related_publications: true
lang: ko
---

**실제 UR3e에서 자율 선물 포장을 수행하는 계층형 로봇 학습.**

상자를 종이로 포장하는 작업은 단계가 길고, 접촉이 많으며, 변형 가능한 소재를 다룹니다.
START는 이 문제를 세 개의 계층으로 나눕니다.

1. **LLM 과제 계획** (GPT-4o)이 단계 순서를 생성합니다.
2. **단계 조건부 모방 학습** (ACT 트랜스포머)이 시각 정보로 각 단계를 실행합니다.
3. **잔차 강화학습** (SAC)이 힘/토크 피드백으로 접촉력을 온라인 보정합니다.

**실제 로봇 실험 결과**

| 지표 | 결과 |
|---|---|
| 전체 성공률 | 150회 시행 중 **97.3%** |
| 일반화 (소재 3종, 형태 2종, 크기 3종) | 90회 시행 중 **85.6%** |
| 언어 조건부 ACT 기준선 | 20회 시행 중 85% |

**기술 스택:** Python, PyTorch, ACT, SAC, GPT-4o, 힘/토크 제어, ROS, UR3e

[프로젝트 페이지](https://startwrap.github.io/)

관련 논문: {% cite ali2026wraptase ali2025si %}
