---
title: "12/24 Bedrock AgentCoreがガードレールを拡充"
date: 2026-12-24T11:07:31+09:00
tags: ["セキュリティ", "ツール"]
lead: "Amazon Bedrock AgentCoreがサードパーティ製ガードレールに対応し、AIエージェントの安全性を外部で一元管理できるようになる。"
source_name: "AWS Machine Learning Blog"
source_url: "https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/"
rank: 2
---

## ポイント

- Amazon Bedrock AgentCoreがサードパーティ製ガードレールに対応
- プロンプトやモデルの応答に対するセキュリティチェックを外部プロバイダで一元化
- Check PointやNetskopeなど5社のプロバイダが初期サポート対象

## 要約

Amazonは、Amazon Bedrock AgentCoreのポリシー機能において、サードパーティ製のガードレールに対応した一般提供を開始した。これにより、エージェントのプロンプト、モデルの応答、ツールとのやり取りに対するセキュリティチェックを、外部の既存プロバイダで行うことが可能になる。

提供開始時点で利用できるプロバイダは、Check Point AI Guardrails、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security、Zscaler AI Guardの5社であり、CrowdShrikeのサポートも予定されている。AgentCoreポリシーは、これらのプロバイダによる検出結果をもとに、エージェントコードの外部で確定的な許可または拒否の判断を行う。

利用には、対応するAWSアカウント、AgentCoreゲートウェイおよびポリシーエンジン、そして各サードパーティ製ガードレールプロバイダのアクティブなライセンスとAPI認証情報が必要となる。プロバイダへの接続エラーやタイムアウトが発生した場合は、リクエストが拒否される仕様となっている。

## 元記事

- [Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore](<https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/>)（AWS Machine Learning Blog）
