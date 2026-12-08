---
id: rayfin-fabric-apps
title: Rayfin・Fabric apps・Power BI
summary: Rayfin と Fabric apps の一般提供を発表し、DB、認証、バックエンド、企業データを備えるアプリ構築を拡張。OneLake Governance hub の管理や観測機能も組み合わせます。Power BI Pro ユーザーがセマンティックモデルからデータを書き戻せるアプリを作る機能は Preview で提供します。
content_type: announcement
topic: data
tags: [fabric, data, copilot, governance]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#rayfin-and-fabric-apps-reach-general-availability
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#power-bi-introduces-custom-data-app-creation-in-preview
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
---

## 概要

生成した画面を本番アプリへ進めるために、データベース、認証、データ API、ガバナンスをまとめる発表です。分析結果を読むだけでなく、入力や承認などの操作へつなげます。

## 主な発表

- Rayfin と Fabric apps は SQL database や Fabric HorizonDB、既存のセマンティックモデル、Warehouse、Lakehouse と接続します。
- OneLake Governance hub の一元管理、セキュリティ制御、組み込みの可観測性を追加。Copilot Managed Runtime とも接続します。
- Power BI Desktop では自然言語と管理されたセマンティックモデルを使い、入力・更新・データソースへの書き戻しを備えるアプリを構築します。

## 詳細

### アプリの作成から実行まで
Rayfin と Fabric apps は、企業データ、認証、データベース、バックエンドを備えたアプリケーションの構築・展開を支援し、GA となりました。Rayfin の Preview 以降、10万を超えるアプリが作成されたと Microsoft は説明しています。開発者は SQL Database または Fabric HorizonDB を選び、OneLake のセマンティックモデル、ウェアハウス、レイクハウスをアプリへ接続できます。

### ガバナンスと観測
OneLake Governance hub による集中管理、セキュリティ制御、組み込みの観測機能を使い、公開後のアプリを企業環境で管理します。Copilot Managed Runtime と組み合わせることで、作成体験と管理されたホスティングをつなげられます。

### 分析から業務操作へ
Power BI Pro ユーザーは、信頼されたセマンティックモデルを基に、情報を表示するだけでなく入力やデータ更新を行うアプリを作成できます。このカスタムデータアプリ機能は Preview で、Fabric apps の GA と区別して導入可否を確認します。

## 提供状況・注意点

Book of News は Rayfin と Fabric apps を GA、Power BI Pro 向けのデータアプリ作成を Preview としています。Fabric HorizonDB も Preview です。

Microsoft IQ の総合ブログには Fabric apps の対話機能を Preview とする記載があります。アプリ基盤、選ぶ DB、IQ の埋め込み、Power BI からの作成という個別の機能単位で確認してください。

## 参考リンク

- [Book of News: Rayfin と Fabric apps](https://news.microsoft.com/events/ignite/2026/book-of-news/#rayfin-and-fabric-apps-reach-general-availability)
- [Book of News: Power BI データアプリ](https://news.microsoft.com/events/ignite/2026/book-of-news/#power-bi-introduces-custom-data-app-creation-in-preview)
- [Fabric IQ 統合の段階を説明する Microsoft IQ ブログ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
