---
layout: page
permalink: /projects/gap/
title: GAP
description: "학습된 모든 정책의 제로샷 공간 일반화를 위한 사후 기하학적 래퍼"
img: assets/img/projects/gap.jpg
importance: 2
category: research
lang: ko
---

**학습하지 않은 위치에서도, 재학습 없이 정책이 작동하도록.**

ACT나 Diffusion Policy 같은 시각-운동 정책은 물체가 학습 분포 밖으로 이동하면 실패합니다.
GAP은 학습된 정책을 추론 시점에 감싸, 현재 관측을 정책의 학습 좌표계로 변환하고
예측된 동작을 다시 실제 장면으로 변환합니다.

- 대상 물체의 **이동, 회전, 등방성 크기 변화**에 대응합니다.
- **재학습, 추가 시연, 카메라 변경이 필요 없습니다.**
- DMP 기반의 가산 보정으로 시각 의존적인 실패 사례를 처리합니다.
- 정책에 독립적이며, ACT와 Diffusion Policy로 검증했습니다.

**검증:** UR3e로 실제 상자 포장과 펙 삽입(peg-in-hole) 실험을 수행했으며,
**물체가 움직이는 동적 조건에서도 5회 중 5회 성공**했습니다.

이 연구는 ANR-JST 엣지 AI 중간 합동 워크숍(일본-프랑스 ASTERIX 프로젝트, 2026)에서 **최우수 포스터상**을 받았습니다.

**기술 스택:** Python, PyTorch, SE(3) 변환, 순/역기구학, Dynamic Movement Primitives, UR3e
