---
title: "11/30 Anthropicがコードレビュー自動化の手法を公開"
date: 2026-11-30T12:03:41+09:00
tags: ["Anthropic", "ツール"]
lead: "Anthropicが開発するAIエージェント「Claude Code」チームのコードレビュー術が明かされた。"
source_name: "@IT"
source_url: "https://atmarkit.itmedia.co.jp/ait/articles/2611/30/news027.html"
rank: 3
---

## ポイント

- Claude Codeチームのコードレビューの自動化手法が公開された
- PRの大部分をClaudeが事前にレビューし差し戻しが40％減少した
- リスクの度合いに応じて人間による承認プロセスが厳密に管理される

## 要約

AnthropicはAIコーディングエージェント「Claude Code」の開発チームにおけるコードレビューの運用フローを公開した。PRの大部分をClaudeに自動レビューさせることで、人間の負担を軽減しつつ差し戻しを40％以上削減している。

レビューのパイプラインでは、テストの実行やビルド、バグの自動探索などを経てから人間が最終承認を行う。リスクに応じて承認に必要な人数が変わり、エージェントによる自動レビューは人間の承認の代わりにはならない仕組みとなっている。

この機能は「Claude Code for Team」および「Enterprise」プランで提供され、リポジトリのルールやCLAUDE.mdなどの設定ファイルに基づいて動作する。

## 元記事

- [「まだPRで疲弊してるの？」 1日3万の変更をさばくAnthropicが明かす、差し戻し40％減のコードレビュー術](<https://atmarkit.itmedia.co.jp/ait/articles/2611/30/news027.html>)（@IT）
