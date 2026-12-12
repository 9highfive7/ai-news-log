---
title: "12/12 MozillaがGPT-6でFirefox検証"
date: 2026-12-12T20:39:31+09:00
tags: ["OpenAI", "セキュリティ", "ツール"]
lead: "MozillaがGPT-6 Cyberを活用したエージェント型ワークフローにより、約3週間で146件のFirefoxの不具合を発見した。"
source_name: "OpenAI News"
source_url: "https://openai.com/business/customer-stories/mozilla-firefox-security"
rank: 3
---

## ポイント

- GPT-6 Cyberを活用したワークフローで約3週間で146件の不具合を検出
- エージェントが脆弱性を検証し、再現可能なテストケースと修正パッチを生成
- 過去の脆弱性データを活用したバリアントスキャンにより新たな不具合を発見

## 要約

Mozillaは、OpenAIのGPT-6 Cyberを組み込んだエージェント型の検証ワークフローを構築し、ブラウザのソースコード解析やファジングツールによる脆弱性テストを実施した。

約3週間のテストにより、17件の深刻な問題を含む146件の不具合を発見した。仮想環境上のエージェントが脆弱性を検証し、決定論的なチェックや二次エージェントによる検証を経て、極めて低い誤検知率で修正パッチやテストケースを生成した。

過去の深刻な脆弱性のパターンに基づくバリアントスキャンなども導入されており、Mozillaは今後もコミットスキャンの拡張やパッチ生成の精度向上を進める方針である。

## 元記事

- [How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](<https://openai.com/business/customer-stories/mozilla-firefox-security>)（OpenAI News）
