---
id: business-apps
title: Dynamics 365・Salesforce 連携
summary: Dynamics 365 Sales と ERP apps の Copilot プラグインが一般提供。営業計画、会議準備、案件の優先順位付け、調達などを Copilot の中で進められます。Salesforce in Copilot は Preview、Sales Cloud in Teams は Pilot。Salesforce Data 360 と Fabric 間の Data Federation も一般提供となります。
content_type: announcement
topic: copilot
tags: [copilot, agents, data, fabric]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#dynamics-365-crm-and-erp-plugins-now-available-in-copilot
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-salesforce-announce-salesforce-in-copilot-teams-and-fabric
  - https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/
---

## 概要

Copilot に CRM・ERP の文脈と操作を取り込み、メールや会議の情報と業務システムのデータを使って仕事を進める連携を拡張します。

## 主な発表

- Dynamics 365 Sales プラグインはアカウント計画、会議準備、案件リスクの確認、PowerPoint の作成に対応。ERP apps プラグインは Cowork や Excel で調達・財務の手順を扱います。
- Salesforce in Copilot は既存の Salesforce 権限と認証済み MCP 接続を使います。Sales Cloud in Teams では案件、目標進捗、通知、事前資料を扱います。
- Salesforce Data 360 は Data Federation により、対応する Fabric OneLake のデータを元の場所に保持したままクエリできます。

## 詳細

### Copilot の会話から CRM・ERP の仕事へ
Dynamics 365 Sales のプラグインは、アカウント計画の作成、会議の準備、案件のリスク確認、営業向け PowerPoint の作成を支援します。ERP apps プラグインは、Copilot Cowork や Excel から調達・財務の業務情報を参照し、関連する業務フローを実行します。業務担当者は、システムを切り替えずに作業を進められます。

### Salesforce との接続
Salesforce in Copilot は、既存の Salesforce のアクセス許可と認証済み MCP 接続を使い、Copilot から CRM データを扱います。Sales Cloud in Teams は Teams 内で案件や目標進捗を確認し、通知を受け取り、会議前の準備を行う体験です。Salesforce Data 360 と Fabric の Data Federation は、データを移動させず OneLake 上の情報をクエリする構成を提供します。

### 移行支援
Dynamics 365 Activate は Salesforce から Dynamics 365 Sales への移行を支援します。SAP ECC から Dynamics 365 ERP への移行支援は、環境の評価、要件の検討、設定とデータ移行を含む段階的な展開として発表されました。移行後の業務データ、権限、プロセスが正しく引き継がれることを担当者が確認します。

## 提供状況・注意点

Dynamics 365 Sales と ERP apps は GA。Salesforce in Copilot は Preview、Sales Cloud in Teams は Pilot、Data Federation は GA と発表しています。

Dynamics 365 Activate の Salesforce 移行は GA。SAP ECC から ERP への移行支援は、発表日から数週間にわたって機能を順次展開する計画です。移行対象の調査・要件分析・設定・データ移行を含み、プロジェクト担当者による検証を前提とします。

## 参考リンク

- [Book of News: Dynamics 365 プラグイン](https://news.microsoft.com/events/ignite/2026/book-of-news/#dynamics-365-crm-and-erp-plugins-now-available-in-copilot)
- [Book of News: Salesforce との連携](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-salesforce-announce-salesforce-in-copilot-teams-and-fabric)
- [業務別プラグインの公式説明](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
