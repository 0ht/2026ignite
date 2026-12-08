---
id: fabric-databases
title: Fabric HorizonDB・Database Hub
summary: Microsoft Fabric HorizonDB をサーバーレス PostgreSQL として Preview で発表。OneLake の分析データと業務 DB をつなぎます。複数環境の DB を検出・監視・管理する Database Hub は一般提供、SQL と PostgreSQL の障害や性能を調べる Database agents は Preview で追加します。
content_type: announcement
topic: data
tags: [fabric, data, agents]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-fabric-horizondb-brings-postgresql-to-fabric-in-preview
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#database-hub-in-fabric-generally-available-sql-and-postgresql-database-agents-in-preview
---

## 概要

Fabric 内のアプリ用データベースと、複数環境にまたがる DB 運用の入口を拡張します。Azure HorizonDB の GA と、Fabric 内の新サービスの Preview を分けて捉えます。

## 主な発表

- Fabric HorizonDB は需要に応じた自動スケール、アイドル時の停止とクエリ時の再開を行うサーバーレス PostgreSQL です。
- Translytical queries、ミラーリング、Reverse ETL により、業務 DB と OneLake・Fabric Data Warehouse の分析結果をつなぎます。
- Database Hub は Azure、Fabric、オンプレミス、他クラウドの DB を扱います。Database agents は既存の ID と承認境界の下で問題の説明、修正提案、承認済みの操作を支援します。

## 詳細

### Fabric 内のサーバーレス PostgreSQL
Fabric HorizonDB は、短時間の実験や変動するアプリ負荷に合わせて数秒でプロビジョニングし、需要に応じて自動スケールするサーバーレス PostgreSQL として Preview で発表されました。アイドル時には停止し、次のクエリで再開するため、利用が断続的なアプリやエージェント生成アプリを対象にします。

### 運用データと分析を接続
Translytical queries は一つの PostgreSQL クエリから HorizonDB のライブデータと OneLake の分析データを組み合わせます。ミラーリングは HorizonDB のテーブルを別のパイプラインなしで Fabric にコピーし、Reverse ETL は Fabric Data Warehouse で強化したデータをアプリやエージェントが利用する HorizonDB 側へ戻します。

### データベース運用を一元化
Database Hub は Azure、Fabric、オンプレミス、他クラウドのデータベースを検出・監視・管理する GA 機能です。Preview の Database agents は SQL・PostgreSQL の健全性や性能の信号を監視し、問題の説明、修正案、承認済みの操作を支援します。既存の ID、承認、監査境界のもとで動作する設計です。

## 提供状況・注意点

Fabric HorizonDB は Preview。Database Hub は GA、Database agents は Preview。対応する DB サービスや SQL・PostgreSQL の機能範囲を確認してください。

## 参考リンク

- [Book of News: Fabric HorizonDB](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-fabric-horizondb-brings-postgresql-to-fabric-in-preview)
- [Book of News: Database Hub と Database agents](https://news.microsoft.com/events/ignite/2026/book-of-news/#database-hub-in-fabric-generally-available-sql-and-postgresql-database-agents-in-preview)
