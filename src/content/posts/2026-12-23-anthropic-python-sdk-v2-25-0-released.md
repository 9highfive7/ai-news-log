---
title: "12/23 AnthropicがPython SDKのv2.25.0を公開"
date: 2026-12-23T10:54:20+09:00
tags: ["Anthropic", "ツール"]
lead: "AnthropicがPython SDKのv2.25.0をリリースし、レスポンスの継続生成やClaude Tag Bundlesなどの新機能を追加した。"
source_name: "Anthropic SDK（GitHubリリース）"
source_url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.25.0"
rank: 2
---

## ポイント

- 制限で停止したレスポンスを継続できるレジューム機能を追加
- Claude Tag Bundlesの作成やドメイン設定をサポート
- stop_details型がユニオン型へ変更され事前の型確認が必要に

## 要約

Anthropicは、Python SDKのバージョン2.25.0を新たに公開した。

今回のアップデートでは、制限に達して停止したレスポンスを再開できるレジューム機能や、サーバー側のタイムアウト設定、Claude Tag Bundlesの作成および管理機能が追加された。また、ベータ版のstop_details型にschema_enforcement_failedが追加され、ストリーミング時の不完全なブロック処理やミドルウェアとしてBetaAutoResumeMiddlewareが導入されている。

ベータ型の変更としてstop_detailsがユニオン型になったため、拒否に関するフィールドを読み取る前に型の確認が必要となる。そのほか、ローカルファイル処理の修正や、クラウドプラットフォームクライアント向けのメソッド制御などが含まれている。

## 元記事

- [Anthropic Python SDK v2.25.0](<https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.25.0>)（Anthropic SDK（GitHubリリース））
