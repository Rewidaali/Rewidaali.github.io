---
layout: page
permalink: /projects/gap/
title: GAP
description: "学習済みの任意の方策をゼロショットで空間的に汎化させる事後的な幾何ラッパー"
img: assets/img/projects/gap.jpg
importance: 2
category: research
lang: ja
---

**一度学習した方策を、学習していない場所でも再学習なしで動かす。**

ACTやDiffusion Policyのような視覚運動方策は、物体が学習時の分布の外に移動すると失敗します。
GAPは学習済みの任意の方策を推論時に包み込み、現在の観測を方策の学習座標系へ写像し、
予測された動作を実際のシーンへ写像し直します。

- 対象物体の**並進・回転・等方スケーリング**に対応します。
- **再学習・追加デモ・カメラ変更は一切不要**です。
- DMPに基づく加算的な補正により、視覚に強く依存する失敗ケースにも対応します。
- 方策に依存しない手法で、ACTとDiffusion Policyで検証しています。

**検証：** UR3eを用いた実機での箱のラッピングとペグ挿入を行い、
**物体が動的に移動する条件でも5回中5回成功**しました。

本研究は ANR-JST Edge AI 中間合同ワークショップ（日仏 ASTERIX プロジェクト、2026年）で
**ベストポスター賞**を受賞しました。

**使用技術：** Python, PyTorch, SE(3)変換, 順・逆運動学, Dynamic Movement Primitives, UR3e
