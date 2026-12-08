---
id: azure-horizondb
title: Azure HorizonDB
summary: PostgreSQL 互換のマネージドデータベースが一般提供。Entra ID、Private Endpoint、マネージド ID、暗号化、複数ゾーンでの保護を組み合わせます。DB 内の AI モデル管理、SQL からモデルを呼ぶ AI Functions・AI Pipelines、Fabric へのミラーリングは Preview。Fabric HorizonDB とは提供形態と段階を区別します。
content_type: announcement
topic: data
tags: [azure, data, fabric]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-horizondb-generally-available-for-mission-critical-applications
  - https://learn.microsoft.com/en-us/azure/horizondb/overview/overview
  - https://techcommunity.microsoft.com/blog/adforpostgresql/horizondb-postgresql-for-enterprises-developers-and-agents-on-azure-and-fabric/4573498
---

## 概要

Azure HorizonDB は、トランザクションデータとベクトル検索・AI を組み合わせる PostgreSQL 互換サービスです。可用性と管理されたセキュリティを備えた本番向け基盤として GA を発表しました。

## 主な発表

- Entra ID 認証、Private Endpoint、ユーザー割り当てマネージド ID、サービス管理・顧客管理キー、複数ゾーンのレプリケーションを提供します。
- AI モデル管理、AI Functions、AI Pipelines を追加し、SQL からのモデル呼び出しやランキングを支援します。
- VS Code の PostgreSQL 拡張は DB 管理やクエリ計画・監視に対応。Fabric へのミラーリングで分析との接続を広げます。

## 詳細

### PostgreSQL 互換のマネージドサービス
Azure HorizonDB は、既存の PostgreSQL の知識やツールを使ってミッションクリティカルなアプリケーションを構築するためのフルマネージドサービスです。ベクトル検索と AI 機能をトランザクションデータの近くで利用し、アプリケーション側の統合負担を抑えます。

### セキュリティと継続性
Microsoft Entra ID、Private Endpoint、ユーザー割り当てマネージド ID によるアクセス・ネットワーク制御を備えます。保存データのサービス管理キーまたは顧客管理キー、暗号化された接続、複数ゾーンのレプリケーションと分散ストレージを組み合わせ、機密データの保護と復旧性を支援します。

### AI と開発ツール
モデル管理、SQL からモデルを呼び出す AI Functions と AI Pipelines は Preview です。VS Code の PostgreSQL 拡張は GA で、クエリプランや監視などを開発者のツールにまとめます。Fabric へのミラーリングは Preview で、運用データを分析データと並べて扱う用途を対象にします。

### 計算とストレージの分離

Microsoft Learn は、PostgreSQL を実行する計算ノードと共有ストレージを分離し、書き込みの WAL を耐久性のあるログサービスに保存する設計を説明しています。ストレージはデータの増加に合わせて拡張され、読み取りノードは共有ストレージを使います。クラスタには書き込みノードが1つあり、読み取りノードを追加して読み取り負荷を分散できます。

高可用性には少なくとも2ノードが必要です。書き込みエンドポイントはフェールオーバー後に新しい書き込みノードへ接続し、読み取りエンドポイントは読み取りノードへ振り分けます。読み取り側には最新のコミットが直ちに反映されない場合があるため、直後の更新結果が必要な処理は読み書き用エンドポイントを使います。

### 応用シナリオ：運用データと AI 分析

業務アプリがトランザクションを処理しながら、関連する文書の検索やデータの分類を行う場合、ベクトル検索や Preview の AI Functions / Pipelines を検討できます。Fabric へのミラーリングを使う場合は、運用データと分析データの更新タイミング、参照権限、復旧手順を確認します。AI 処理は外部モデルの利用条件や費用も含めて評価します。

### 設計・移行時の注意

クラスタ作成時に選ぶ PostgreSQL のメジャーバージョン、暗号化方式、geo 冗長バックアップは後から変更できないと Learn に記載されています。2026年11月30日更新の同資料は独立した read pool を未提供と記載しているため、読み取り分離の設計では現在の対応状況を確認します。PostgreSQL 互換性に加え、利用中の拡張機能やクエリ、接続、復旧を移行前に検証します。

## 提供状況・注意点

Azure HorizonDB と VS Code の PostgreSQL 拡張は GA。AI モデル管理、AI Functions、AI Pipelines、Fabric ミラーリングは Preview。

同時に発表された Microsoft Fabric HorizonDB は Preview のサーバーレス PostgreSQL です。Azure のサービスと Fabric 内のサービスについて、対応機能と運用・課金条件を分けて確認してください。

## 参考リンク

- [Book of News: Azure HorizonDB](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-horizondb-generally-available-for-mission-critical-applications)
- [Microsoft Learn: Azure HorizonDB の構成と制約](https://learn.microsoft.com/en-us/azure/horizondb/overview/overview)
- [HorizonDB の Azure・Fabric 公式解説](https://techcommunity.microsoft.com/blog/adforpostgresql/horizondb-postgresql-for-enterprises-developers-and-agents-on-azure-and-fabric/4573498)
