---
title: "12/25 AnthropicがClaudeのJSON保証を廃止"
date: 2026-12-25T11:01:42+09:00
tags: ["Anthropic", "ツール"]
lead: "AnthropicはClaudeのバージョン5.6以降において、JSON構造の出力を保証する機能の廃止を発表した。"
source_name: "GIGAZINE"
source_url: "https://gigazine.net/news/20261224-claude-json-structured-outputs/"
rank: 3
---

## ポイント

- Claude 5.6以降でJSON構造の確実な出力保証が廃止される
- スキーマ不一致の失敗時にもバックグラウンドのトークン料金が請求される
- リクエストごとのツール上限が256に引き上げられる

## 要約

Anthropicは、Claudeのバージョン5.6以降において、指定したJSON Schemaに従う構造化出力の保証を取りやめると発表した。これにより、スキーマに合致しないJSONが返される場合が発生するようになる。

バージョン5.6以降では、スキーマに従えなかった場合でもAPIは成功を返し、レスポンス内に「schema_enforcement_failed」フラグが含まれる仕様に変更される。開発者は出力を手動で検証する必要があり、失敗した場合でもバックグラウンドで生成されたテキスト分の料金が請求される。

Amazon Bedrockでは不正な呼び出しが即座に拒否されるなどプラットフォームによって動作が異なり、Anthropicは出力の途切れを防ぐためにmax_tokensの予算を約2倍に増やすことを推奨している。一方で、リクエストごとのツール上限が256に引き上げられるなどの仕様変更も含まれている。

## 元記事

- [AnthropicがClaude 5.6でJSON出力の保証を廃止し失敗時にも課金へ](<https://gigazine.net/news/20261224-claude-json-structured-outputs/>)（GIGAZINE）
