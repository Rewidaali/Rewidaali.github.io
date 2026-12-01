---
layout: page
permalink: /projects/start/
title: START
description: "長時間の柔軟物マニピュレーションのためのサブタスク認識型ロボットトランスフォーマー"
img: assets/img/projects/start.jpg
importance: 1
category: research
related_publications: true
lang: ja
---

**実機UR3eによる自律ギフトラッピングのための階層型ロボット学習。**

箱を紙で包む作業は、手順が長く、接触が多く、さらに柔軟な素材を扱う難しいタスクです。
STARTはこの問題を三つの層に分けて解きます。

1. **LLMによるタスク計画**（GPT-4o）がフェーズの順序を生成します。
2. **フェーズ条件付き模倣学習**（ACTトランスフォーマー）が視覚情報から各フェーズを実行します。
3. **残差強化学習**（SAC）が力覚センサのフィードバックを用いて接触力をオンラインで補正します。

**実機での結果**

| 指標 | 結果 |
|---|---|
| 全体の成功率 | 150試行で **97.3%** |
| 汎化性能（素材3種・形状2種・サイズ3種） | 90試行で **85.6%** |
| 言語条件付きACT（ベースライン） | 20試行で 85% |

**使用技術：** Python, PyTorch, ACT, SAC, GPT-4o, 力制御, ROS, UR3e

[プロジェクトページ](https://startwrap.github.io/)

関連論文：{% cite ali2026wraptase ali2025si %}
