---
id: mdash
title: Codename MDASH
summary: AI エージェントによるコードセキュリティシステムを対象組織向け Preview で提供。攻撃対象の把握、コード検査、エージェント間での検証、重複排除と可能な範囲での再現を組み合わせます。大規模リポジトリの分割、進捗の可視化、結果の品質とモデル対応を改善します。
content_type: announcement
topic: security
tags: [security, agents, github]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#codename-mdash-a-new-agentic-code-security-system-available-in-preview
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-foundry-adds-new-ai-models-for-coding-images-security
---

## 概要

MDASH は検出数を増やすだけでなく、検証された指摘をセキュリティと開発チームへ渡すことを目標とする仕組みです。

## 主な発表

- 100 を超える専門エージェントを四段階のパイプラインで使用。攻撃対象の把握、検査、検証、重複排除・再現を進めます。
- Repository sharding は大きなコードベースを論理単位に分け、処理するトークンを減らします。
- スキャンの段階、経過時間、結果が利用できる時点を見やすくし、誤検出と低品質な指摘を減らす改善を加えます。

## 詳細

### 指摘を検証する多段階パイプライン
MDASH は100を超える専門エージェントを使い、攻撃対象を把握し、コードを検査したうえで、エージェント間の検討によって指摘を検証します。重複した結果を整理し、可能な場合は脆弱性を引き起こす入力で再現します。セキュリティチームへ渡す結果の品質と根拠を高める構成です。

### 大規模リポジトリとスキャンの進捗
Repository sharding はリポジトリを論理的な単位に分けて分析し、スキャンごとのトークン消費を抑えます。スキャン段階、完了した作業、経過時間、結果が利用可能になるタイミングも表示し、規模の大きいコードベースで進捗を把握しやすくします。

### モデルと利用条件
新しい品質改善とモデル対応は Preview です。Microsoft は MAI Cyber 1.1 Flash などを対応対象に追加し、評価完了後に MAI-Cyber-2 を利用する計画を示しています。アクセス可能なモデル、リポジトリ条件、スキャン結果の確認方法はプレビュー参加条件に従います。

## 提供状況・注意点

参加条件を満たす組織向けの Preview。モデルの対応も段階的です。Book of News は MAI Cyber 1.1 Flash を含む対応拡張と、評価完了後の MAI-Cyber-2 利用予定を記載しています。

別のモデル紹介節では MAI-Cyber-2-Flash を MDASH 内の Preview としています。各モデルのアクセス、スキャン対象、利用可能な機能はサービス側の条件を確認してください。

## 参考リンク

- [Book of News: Codename MDASH](https://news.microsoft.com/events/ignite/2026/book-of-news/#codename-mdash-a-new-agentic-code-security-system-available-in-preview)
- [Book of News: Foundry の新しい AI モデル](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-foundry-adds-new-ai-models-for-coding-images-security)
