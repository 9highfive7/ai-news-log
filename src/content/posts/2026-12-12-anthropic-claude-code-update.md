---
title: "12/12 AnthropicがClaude Code更新"
date: 2026-12-12T20:39:31+09:00
tags: ["Anthropic", "ツール", "セキュリティ"]
lead: "Anthropicは開発支援ツール「Claude Code」を更新し、サンドボックス機能の拡張や多数の不具合修正を実施した。"
source_name: "Claude Code（GitHubリリース）"
source_url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.346"
rank: 4
---

## ポイント

- macOSでサンドボックス内のGitリポジトリ作成が可能になった
- OpenTelemetryのトレース機能やエラー監視が拡充された
- 長時間の会話や背景セッションに関する不具合が多数修正された

## 要約

Anthropicは開発支援ツール「Claude Code」の最新バージョンv2.1.346を公開した。

今回のアップデートでは、macOS環境でサンドボックス内からGitリポジトリを新規作成やクローンできる機能が追加された。また、OpenTelemetryのトレーススパンにカスタムシステムプロンプトやエラー種別、ツール名を含める機能が導入され、失敗したターンにはエラーのステータスが付与されるようになっている。

さらに、プラグイン削除時の秘密情報に関する警告機能が追加されたほか、長大な会話の処理失敗や不要なワークツリー削除などの不具合が多数修正されている。

## 元記事

- [Claude Code v2.1.346](<https://github.com/anthropics/claude-code/releases/tag/v2.1.346>)（Claude Code（GitHubリリース））
