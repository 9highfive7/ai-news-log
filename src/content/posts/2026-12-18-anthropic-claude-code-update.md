---
title: "12/18 AnthropicがClaude Code更新"
date: 2026-12-18T10:07:57+09:00
tags: ["Anthropic", "ツール"]
lead: "Anthropicは開発支援ツール「Claude Code」の最新バージョンを公開し、複数ブランチの一括レビュー機能などを追加した。"
source_name: "Claude Code（GitHubリリース）"
source_url: "https://github.com/anthropics/claude-code/releases/tag/v2.1.352"
rank: 5
---

## ポイント

- 複数ブランチをまとめてレビューする機能を追加
- MCPツールのパラメータ制御やプラグイン移行設定を導入
- 長大セッションの肥大化や各種不具合を修正

## 要約

Anthropicは2026年12月、開発支援ツール「Claude Code」の最新アップデートとなるv2.1.352を公開した。

本バージョンでは、単一の実行でブランチとその積み重ねをまとめてレビューする「/code-review --stack」コマンドや、MCPツールのパラメータに対する拒否・確認ルールをサポートした。また、組織がユーザーを管理されたマーケットプレイスのコピーへ移行できる「pluginRedirects」設定や、セッション内のリポジトリ用タブ機能が追加されている。さらに、RustプロジェクトでのAnthropic SDK利用への切り替えや、Google Cloud上のClaudeモデルにおけるファストモード（/fast）の対応など、多数の新機能が盛り込まれた。

運用面の修正として、未保存のバックアップセッションが消える問題や、長大セッションにおけるトランスクリプトの肥大化、AWS BedrockやVertex等での長文エラーといった多数の不具合が解消されている。

## 元記事

- [Claude Code v2.1.352](<https://github.com/anthropics/claude-code/releases/tag/v2.1.352>)（Claude Code（GitHubリリース））
