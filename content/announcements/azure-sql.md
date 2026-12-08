---
id: azure-sql
title: Azure SQL
summary: SQL Managed Instance の Next-gen General Purpose でゾーン冗長と柔軟なメモリ設定が一般提供。Always On 可用性グループを扱う MI link も一般提供となります。Azure SQL Database エンジンをローカルで動かすコンテナーは Preview で、クラウドへの移行前に開発や統合テストを行う用途を対象にします。
content_type: announcement
topic: data
tags: [azure, data]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-sql-expands-modernization-resiliency-and-local-development-options
  - https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/high-availability-sla-local-zone-redundancy?view=azuresql
---

## 概要

Azure SQL の更新は既存 SQL Server の移行・災害対策、マネージド環境の可用性、ローカル開発の三つに分かれます。

## 主な発表

- MI の Next-gen General Purpose にゾーン冗長を追加。Premium-series のゾーン冗長インスタンスでは CPU と独立してメモリを調整できます。
- MI link は複数 DB を含む SQL Server Always On 可用性グループを扱い、ほぼリアルタイムの複製で移行と災害対策を支援します。
- Azure SQL Database container は同じエンジン、T-SQL、接続プロトコル、ドライバー動作をローカルで使う開発環境です。Ledger、ベクトル検索、埋め込みのワークフローも対象です。

## 詳細

### Managed Instance の可用性と容量
Next-gen General Purpose では、対応リージョンでゾーン冗長構成を GA とし、データセンター障害への耐性を高めます。Premium 系ハードウェアではメモリを CPU 容量とは独立して調整でき、必要なメモリ量に合わせるためだけにコア数を増やす構成を避けられます。

### 移行・災害復旧
Azure SQL Managed Instance link は複数データベースを含む SQL Server Always On 可用性グループを GA でサポートします。グループ内データベースを一つのリンクでほぼリアルタイムに複製し、Azure への移行や災害復旧に利用できます。

### ローカル開発
Azure SQL Database container は Azure サブスクリプションなしでデータベースエンジンをローカル実行する Preview 機能です。クラウドと同じ T-SQL、システムビュー、接続プロトコルを使い、ベクトル検索や統合テストを開発・CI 環境で検証できます。コンテナーは無料提供予定ですが、クラウドデータベースやモデル利用料は別です。

### ゾーン冗長の構成と制約

Next-gen General Purpose は計算とストレージを分離した構成で、インスタンスのデータ・ログに Azure Elastic SAN を使います。ゾーン冗長には Elastic SAN の ZRS が必要です。SQL Managed Instance 自体がゾーン冗長に対応する複数ゾーンのリージョンでも、Elastic SAN ZRS の提供状況によって Next-gen General Purpose を利用できない場合があります。

ゾーン冗長は同一リージョン内のゾーン障害への耐性を高めます。リージョン全体の災害に備えるには、フェールオーバーグループや geo 冗長バックアップからの復元を別途検討します。ゾーン間のネットワーク遅延がトランザクションのコミット時間に影響する場合があるため、実際の OLTP 負荷と接続再試行を検証します。

### 応用シナリオ：既存 SQL Server の段階的移行

複数データベースを含む可用性グループを MI link で複製し、移行先の機能互換性と性能を評価してから切り替える構成を検討できます。複製の遅延、切り替え手順、アプリの再接続、復旧目標は環境別に確認します。開発者は SQL Database container をローカルのテストに使い、クラウド固有のネットワークや運用構成は Azure 上でも検証します。

## 提供状況・注意点

MI の上記拡張は GA。Azure SQL Database container は Preview。ローカル開発は Azure サブスクリプションやカード登録を要せず無料としていますが、クラウド DB とモデル利用の費用はそれぞれ発生します。

## 参考リンク

- [Book of News: Azure SQL](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-sql-expands-modernization-resiliency-and-local-development-options)
- [Microsoft Learn: Managed Instance のローカル冗長とゾーン冗長](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/high-availability-sla-local-zone-redundancy?view=azuresql)
