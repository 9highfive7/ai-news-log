---
title: "12/12 AWSがClaude Managed Agentsを発表"
date: 2026-12-12T20:39:31+09:00
tags: ["Anthropic", "ツール"]
lead: "Amazon Bedrock向けに長期間自律動作するエージェントを構築できる新機能がプレビュー提供された。"
source_name: "AWS Machine Learning Blog"
source_url: "https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/"
rank: 2
---

## ポイント

- Amazon Bedrock上で長期間自律動作するエージェント機能がプレビュー提供された
- エージェントループやセッション管理をマネージドサービスとして実行する
- ツールは利用者側で制御する環境内で動作し、IAMロールでアクセスを管理する

## 要約

AWSは、Amazon Bedrock上で長期間自律動作するエージェントを構築・実行できる「Claude Managed Agents」のプレビュー提供を開始した。これまで開発者が個別に実装していたエージェントループやセッション状態の管理をマネージドサービスとして提供する。

エージェント定義、ツールを実行する環境、会話セッション、イベントメッセージの4つのブロックで構成される。ツールは利用者が制御する環境内で実行され、AWSアカウント内のIAMロールやAWS PrivateLinkによるセキュアな接続に対応する。

現在はプレビュー段階であり、利用には「ManagedAgentsExecutionRole」タグを付与したIAMロールの設定が必要となる。

## 元記事

- [Introducing Claude Managed Agents for Amazon Bedrock (preview)](<https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/>)（AWS Machine Learning Blog）
