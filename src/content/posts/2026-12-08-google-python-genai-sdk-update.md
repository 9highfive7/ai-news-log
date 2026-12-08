---
title: "12/8 GoogleがPython向けGen AI SDKを更新"
date: 2026-12-08T16:22:05+09:00
tags: ["Google", "ツール"]
lead: "GoogleはPython向けGen AI SDKのバージョン3.8.0をリリースし、画像関連の機能やInteractions APIの拡張を行った。"
source_name: "Gemini SDK（GitHubリリース）"
source_url: "https://github.com/googleapis/python-genai/releases/tag/v3.8.0"
rank: 2
---

## ポイント

- ImageConfigに背景やタスク設定機能を追加
- HTTP 529エラーのデフォルトリトライに対応
- GenerateContentResponseUsageMetadataでservice_tierを公開

## 要約

GoogleはPython向けGen AI SDKのバージョン3.8.0を公開した。

今回の更新では、ImageConfigへの背景やタスクの追加、Part.image_metadataの実装が行われたほか、Interactions APIに画像設定やメタデータ、引用フィールドが追加された。また、GenerateContentResponseUsageMetadataでのservice_tierの公開や、Gemini Developer APIにおけるCandidate.finishMessageの保持といったバグ修正も含まれている。

HTTP 529エラーのデフォルトでのリトライ処理が追加されており、この機能は2027年1月15日以降に有効となる予定である。

## 元記事

- [Google Gen AI Python SDK v3.8.0](<https://github.com/googleapis/python-genai/releases/tag/v3.8.0>)（Gemini SDK（GitHubリリース））
