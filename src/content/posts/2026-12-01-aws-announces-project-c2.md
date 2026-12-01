---
title: "12/1 AWSが数学的検証を行うProject C2を発表"
date: 2026-12-01T18:05:31+09:00
tags: ["ツール"]
lead: "AWSはAIと数学的検証を組み合わせて極めて稀なバグを発見・修正するProject C2を発表した。"
source_name: "Publickey"
source_url: "https://www.publickey1.jp/blog/26/awsproject_c2ailean.html"
rank: 1
---

## ポイント

- AIと数学的検証を組み合わせたNeurosymbolic AIを採用している
- Lean言語を用いてコードと仕様の整合性を形式的に検証する
- Amazon Auroraなどですでに多数のバグを発見し修正している

## 要約

Amazon Web Servicesは、AIエージェントと数学的論理の検証を組み合わせてバグを発見・修正するソリューション「Project C2」を発表した。AIが仕様とコードから数学的証明言語のLeanコードを生成し、境界付きモデル検査を用いて実際のコードと挙動が一致するかを検証する仕組みを採用している。

AIは自動でテストコードを作成してバグの存在を実証し、修正案の適用までを行う。すでにAmazon Auroraなどの社内サービスや、オープンソースのデータベースなど約800件のバグ発見に貢献している。

現時点では特定の顧客向けに提供されており、今後は順次アクセスできる対象を拡大する計画となっている。

## 元記事

- [［速報］AWS、数学的に厳密なデバッグを行える「Project C2」発表。AIエージェントに仕様とコードからLeanコードを生成させて論理的に検証](<https://www.publickey1.jp/blog/26/awsproject_c2ailean.html>)（Publickey）
