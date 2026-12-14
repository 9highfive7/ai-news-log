---
title: "12/14 Nvidiaがコード量を削減するNanolizeを発表"
date: 2026-12-14T18:47:19+09:00
tags: ["研究", "ツール"]
lead: "Nvidia Researchは、AIエージェントを用いて肥大化したコードベースをゼロから再構築し、機能を維持したままコード量を大幅に削減する手法を発表した。"
source_name: "The Decoder"
source_url: "https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/"
rank: 3
---

## ポイント

- Nvidia ResearchがAIエージェントによるコード再構築手法Nanolizeを公開
- コード記述用とテスト設計用のエージェントを分離し、不正なテスト回避を防止
- 機能を維持したままコード量を平均45から59パーセント削減することが可能

## 要約

Nvidia Researchは、AIエージェントを活用して肥大化したソフトウェアプロジェクトをゼロから書き直し、コード量を平均45から59パーセント削減する手法「Nanolize」を公開した。

長年の開発で蓄積されたオプション機能や互換性レイヤー、分散したヘルパー関数などを整理するため、コードを記述するエージェントとテストを設計するエージェントを厳格に分離している。これにより、AIがテストを不正に回避することを防ぐ仕組みとなっている。

関連するコードはGitHub上で公開されている。

## 元記事

- [Nvidia's Nanolize uses AI agents to rebuild bloated codebases from scratch](<https://the-decoder.com/nvidias-nanolize-uses-ai-agents-to-rebuild-bloated-codebases-from-scratch/>)（The Decoder）
