---
layout: page
permalink: /projects/rstar/
title: RSTAR
description: "マルチエージェントLLMによる自然言語からのロボットワークセル設計"
img: assets/img/projects/rstar.jpg
importance: 3
category: research
lang: ja
---

**一文の指示から、動くロボットセルへ。**

RSTARは、自然言語で書かれた作業内容からロボットワークセルのレイアウトを生成します。
再利用可能なエージェントが設備の選定、タスク計画、ロボットの配置を行い、
制約を満たさない場合はレイアウトを自動で修正します。

| 指標 | 従来 | RSTAR |
|---|---|---|
| タスク分類 | 7/30 | **25/30** |
| レイアウト調整時間 | 210.1 秒 | **25.8 秒**（-87.7%） |

**使用技術：** Python, LLM, マルチエージェントシステム, NSGA-II, 粒子群最適化, CADベースのレイアウト

[プロジェクトページ](https://rewidaali.github.io/RSTAR/)
