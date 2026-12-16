---
title: "12/16 Anthropicが自動モデル選択を導入"
date: 2026-12-16T18:40:25+09:00
tags: ["Anthropic", "ツール"]
lead: "AnthropicはClaude Enterprise向けに、チャットの内容に応じて最適なモデルを自動選択する機能を発表した。"
source_name: "The Decoder"
source_url: "https://the-decoder.com/claude-enterprise-gets-an-automatic-model-router-that-picks-between-haiku-sonnet-and-opus/"
rank: 2
---

## ポイント

- Claude Enterprise向けに自動モデル選択機能「Auto」がベータ版として導入された
- チャットの難易度に応じてHaiku 5.5、Sonnet 5.5、Opus 5.5が自動で切り替わる
- データ保持ゼロなどのセキュリティ要件を満たす環境では利用できない制限がある

## 要約

Anthropicは、Claude Enterpriseのチャットごとに最適なモデルを自動選択する「Auto」オプションをベータ版として公開した。管理者が機能を有効化するとデフォルトで適用される。

「Auto」オプションは最初のメッセージを読み取り、文法修正などの簡単な作業にはHaiku 5.5を、日常的な業務にはSonnet 5.5を、複雑なマルチステップタスクにはOpus 5.5を割り当てる。また、モデルだけでなく推論の度合いも同時に設定する仕組みとなっている。

利用には管理者の有効化が必要であり、チャットとCoworkを統合した新しいインターフェースでのみ動作する。なお、データ保持ゼロの設定やHIPAA対応環境、自己管理型暗号化キーを使用している組織では利用できない。

## 元記事

- [Claude Enterprise gets an automatic model router that picks between Haiku, Sonnet, and Opus](<https://the-decoder.com/claude-enterprise-gets-an-automatic-model-router-that-picks-between-haiku-sonnet-and-opus/>)（The Decoder）
