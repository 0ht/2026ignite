---
id: azure-managed-redis
title: Azure Managed Redis
summary: Redis 8 と開発用 Agent kit を Preview で発表。JSON、検索、時系列、ベクトル検索などを一つの Redis バージョンで扱い、エージェントの文脈やメモリ、類似応答の再利用を支援します。Agent kit は接続、信頼性、ネットワーク、性能に関する設定を確認し、開発者へ改善候補を示します。
content_type: announcement
topic: data
tags: [azure, data, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-managed-redis-previews-redis-8-and-an-agent-kit
  - https://learn.microsoft.com/en-us/azure/redis/agent-kit
  - https://techcommunity.microsoft.com/blog/azure-managed-redis/what%E2%80%99s-new-in-azure-managed-redis-at-microsoft-ignite-2026/4574168
---

## 概要

Redis のデータ型と検索機能をまとめ、AI アプリの開発時に接続設定を確認する支援を追加します。

## 主な発表

- Redis 8 は JSON、検索、時系列、ベクトルなどを統合したバージョンとして Azure Managed Redis に追加されます。
- 類似した要求への応答再利用や、エージェントのメモリ・文脈を保持する用途を想定しています。
- Agent kit はアプリが Redis をどう使うかを確認し、信頼性、ネットワーク、性能へ影響する設定の変更候補を開発者へ提案します。

## 詳細

### Redis 8 に統合するデータ機能
Azure Managed Redis の Redis 8 Preview は JSON、検索、時系列、ベクトル検索など複数のデータ型を一つの Redis バージョンで扱います。アプリケーションは同じ管理サービス上で関連情報の検索や推薦を行い、エージェントへ文脈とメモリを提供できます。

### 開発を支援する Agent kit
Azure Managed Redis agent kit は、アプリケーションの接続方法や Redis の設定を調べ、信頼性、ネットワーク、性能に影響しうる設定を特定して改善案を提示します。開発者は提案を確認し、アプリの使い方に合う変更を選べます。

### 適用範囲
Redis 8 と Agent kit は Preview です。エージェントがメモリや類似応答の再利用に Redis を使う場合は、検索・データモデル・接続設定を合わせて検証します。Agent kit の提案は既存の運用要件に照らして確認します。

### Agent kit の役割

Microsoft Learn は、アプリのコードと AI ワークロードを扱う `redis-code`、Azure Managed Redis の構築・セキュリティ・運用を扱う `azure-redis-infra` の二つの Agent Skills として説明しています。接続の再利用、認証、タイムアウト、再試行、キー設計、有効期限、バックアップ、監視などのレビューに使います。Agent Skills をサポートするアシスタントと、組織の利用ポリシーが前提です。

スキルのインストール自体に Azure サブスクリプションは不要ですが、Azure リソースの作成や変更には別途ツール、サブスクリプション、権限が必要です。スキルはガイダンスを提供するもので、提案の正確性や性能を保証するものではありません。生成されたコードや構成は製品ドキュメントと実環境で確認します。

### 応用シナリオ：エージェントの会話状態と検索

会話状態をキーと期限付きデータとして保持し、関連文脈をベクトル検索する構成を検討できます。`redis-code` でクライアントの接続再利用や失敗時の処理をレビューし、`azure-redis-infra` でネットワーク、ID、可用性、監視の構成を確認します。保存期間、削除方法、利用者・テナント単位の分離、再取得した内容の権限はアプリ側で設計し、実データを使う前に検証します。

## 提供状況・注意点

Redis 8 と Agent kit はともに Preview。既存の Managed Redis で利用するエンジンや機能の互換性、変更提案の内容を確認してから適用してください。

## 参考リンク

- [Book of News: Azure Managed Redis](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-managed-redis-previews-redis-8-and-an-agent-kit)
- [Microsoft Learn: Agent kit の構成、前提条件、制約](https://learn.microsoft.com/en-us/azure/redis/agent-kit)
- [Azure Managed Redis ブログ: Ignite 2026](https://techcommunity.microsoft.com/blog/azure-managed-redis/what%E2%80%99s-new-in-azure-managed-redis-at-microsoft-ignite-2026/4574168)
