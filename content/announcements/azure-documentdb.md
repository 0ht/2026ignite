---
id: azure-documentdb
title: Azure DocumentDB
summary: VS Code 拡張と M10 から M30 の高速クラスター作成が一般提供。Azure Arc と Azure Local で MongoDB 互換ワークロードを実行する選択肢を Preview で追加します。DB・コレクション単位の細かな RBAC も Preview とし、配置先の制御と最小権限を強化します。
content_type: announcement
topic: data
tags: [azure, data, governance]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-documentdb-expands-developer-tools-sovereignty-and-security
---

## 概要

DocumentDB は MongoDB 互換の開発体験を拡張し、ハイブリッド環境やデータの所在地に要件がある用途への選択肢を増やします。

## 主な発表

- VS Code からクラスター、DB、コレクション、文書、クエリを扱います。M10 から M30 は作成の待ち時間を短縮します。
- Azure Arc 対応はハイブリッド・マルチクラウド、Azure Local 対応は自社管理のインフラでの実行を対象にします。
- カスタムロールの適用範囲をデータベースとコレクションへ絞る RBAC を追加します。

## 詳細

### 開発環境の準備
Azure DocumentDB の VS Code 拡張は、クラスター接続、データベースやコレクションの参照、ドキュメント確認、クエリ実行を IDE 内で行える GA 機能です。M10 から M30 のクラスターをほぼ即時にプロビジョニングする機能も GA となり、テストや実験環境の準備時間を短縮します。

### 配置先の選択
DocumentDB enabled by Azure Arc は Azure Arc を通じたハイブリッド・マルチクラウド環境向け、DocumentDB on Azure Local は顧客管理のローカル基盤向けに Preview として発表されました。MongoDB 互換ワークロードをデータ所在地や規制要件に合わせて配置する選択肢を広げます。

### 最小権限での運用
データベース・コレクション単位のカスタムロールと権限設定も Preview です。クラスター全体の権限を広く付与せず、利用者やアプリケーションが必要とする範囲にアクセスを限定できます。

## 提供状況・注意点

VS Code 拡張と対象サイズの高速プロビジョニングは GA。Arc、Azure Local、細粒度 RBAC は Preview。既存のサービスとの互換性や配置条件は、導入先ごとに確認してください。

## 参考リンク

- [Book of News: Azure DocumentDB](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-documentdb-expands-developer-tools-sovereignty-and-security)
