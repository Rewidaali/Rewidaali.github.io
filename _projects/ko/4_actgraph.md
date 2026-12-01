---
layout: page
permalink: /projects/actgraph/
title: ActGraph
description: "사람의 조작 영상에서 의미론적 장면 그래프와 행동 추출"
img: assets/img/projects/actgraph.jpg
importance: 4
category: research
lang: ko
---

**사람이 한 일을 이해하여, 로봇도 할 수 있도록.**

ActGraph는 사람이 물체를 다루는 영상에서 의미론적 장면 그래프와
구체적인 행동 시퀀스를 추출하는 인식 파이프라인입니다.

- 장면 그래프로 물체, 손, 그리고 이들의 관계를 프레임마다 기술합니다.
- 그래프 어텐션 네트워크로 양손 동작을 분류합니다.
- 조건부 그래프 편집기로 양손 시연을 단일 팔 Franka FR3에 맞게 변환합니다.
- 규칙 기반 교사를 이용한 약지도 학습으로 훈련했습니다.

**기술 스택:** Python, PyTorch, 그래프 신경망, 컴퓨터 비전, Franka FR3

[코드](https://github.com/Rewidaali/Actgraph)
