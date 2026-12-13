---
title: "12/13 OpenAIがCodexにマルチステップ対応の永続モードを追加"
date: 2026-12-13T18:23:27+09:00
tags: ["OpenAI", "ツール"]
lead: "OpenAIは、複数段階のタスクを自動で処理し続けるCodexの新機能「永続モード」の詳細を公開した。"
source_name: "The Decoder"
source_url: "https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/"
rank: 1
---

## ポイント

- GPT-6.3 AstraのCodexに複数ステップを自律処理する永続モードが追加された
- 待機中の「Resting」状態ではモデルのトークンを消費しない仕組みになっている
- 一部のタスクではトークン消費量が増え、利用制限に早く達する可能性がある

## 要約

OpenAIは、ChatGPTのデスクトップアプリなどで利用できる「GPT-6.3 Astra」のCodex向けに「永続モード」を導入した。この機能により、ユーザーが毎回指示を出さなくても、アプリ移行や3Dシーンの作成といった複数段階にわたる長時間のプロジェクトを自律的に進行できるようになる。

従来の目標設定機能とは異なり、Codexはフィードバックを反映しながら同じ実行内で作業を再開し、改善の余地があれば自動で反復処理を行う。また、変更の確認や対応を待つ間は「Resting」状態となり、モデルのトークンを消費せずに一時停止する。

永続モードはデフォルトではオフになっており、デスクトップアプリの設定から有効化して無限大アイコンなどで選択できる。一方で、タスクの性質によってはトークン消費量が大幅に増加し、利用制限に早く達する場合があるという注意点も示されている。

## 元記事

- [OpenAI details Codex's Persistent Mode for keeping GPT-6.3 Astra working without repeated prompts](<https://the-decoder.com/openai-details-codexs-persistent-mode-for-keeping-gpt-6-3-astra-working-without-repeated-prompts/>)（The Decoder）
