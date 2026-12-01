---
layout: page
permalink: /projects/actgraph/
title: ActGraph
description: "人の操作動画からの意味的シーングラフと動作の抽出"
img: assets/img/projects/actgraph.jpg
importance: 4
category: research
lang: ja
---

**人が何をしたかを理解し、ロボットが同じことをできるように。**

ActGraphは、人が物体を操作する動画から、意味的なシーングラフと
具体的な動作の系列を抽出する認識パイプラインです。

- シーングラフで、物体・手・それらの関係をフレームごとに記述します。
- グラフアテンションネットワークで両手動作を分類します。
- 条件付きグラフエディタにより、両手のデモを単腕のFranka FR3向けに変換します。
- ルールベースの教師による弱教師あり学習で訓練しています。

**使用技術：** Python, PyTorch, グラフニューラルネットワーク, コンピュータビジョン, Franka FR3

[コード](https://github.com/Rewidaali/Actgraph)
