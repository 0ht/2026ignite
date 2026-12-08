---
id: azure-agentic-operations
title: Azure Monitor・Copilot・SRE Agent
summary: Azure Monitor の自然言語機能と Health models が一般提供となり、テレメトリを業務影響や依存関係と結び付けます。Azure Copilot の Spaces と Custom skills、Oracle・SAP の運用支援、SRE Agent の顧客管理キー、Agent ID、エージェント間連携、Teams・マルチクラウド対応は Preview で拡張します。
content_type: announcement
topic: azure
tags: [azure, agents, governance]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-expands-agentic-operations-with-new-monitoring-ai-capabilities
  - https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831
  - https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974
---

## 概要

エージェントに運用の文脈を与え、障害調査と対処の優先順位付けを支援します。監視情報を増やすだけでなく、依存関係と業務への影響をエージェントが扱える形に整理する発表です。

## 主な発表

- Azure Monitor Health models はテレメトリからリアルタイムのヘルスグラフを作り、アプリ構成、依存関係、業務の優先事項をつなぎます。
- Azure Copilot Spaces と Custom skills は組織の運用の文脈を保持。Azure Workload Center で Oracle と SAP の状態監視や構成確認を拡張します。
- SRE Agent は顧客管理キー、Entra Agent ID・Agent 365 連携、エージェント間の情報とタスク共有、Teams 連携、マルチクラウド調査を追加します。

## 詳細

### テレメトリを業務影響につなぐ
Azure Monitor の自然言語機能は、利用者がクラウドワークロードの計画やデプロイについて質問し、作業の進め方を相談できるようにします。Health models はテレメトリを、アプリケーションの構成要素、依存関係、業務上の優先事項に結び付けたリアルタイムのヘルスグラフへ整理します。障害時には、影響範囲の把握と優先順位付けに使える運用コンテキストを提供します。

### 運用環境に合わせる
Azure Copilot の Spaces と Custom skills は、チーム固有の手順や継続するコンテキストを運用エージェントに持たせます。Azure Workload Center では Oracle と SAP のワークロードに対する健全性監視と構成検証を追加し、クラウド上の運用と業務システムの状態確認をつなぎます。

### SRE Agent の企業向け拡張
Azure SRE Agent は顧客管理キー、Entra Agent ID と Agent 365 による ID・ガバナンス連携を追加します。エージェント間でコンテキストやタスクを共有し、Teams から利用し、マルチクラウドにまたがる調査を行う機能も発表されました。既存の権限、承認、監査の境界内で運用できるかを確認することが重要です。

### ARM の管理面とポリシー

Azure Resource Manager MCP Server は Azure の管理面を MCP 対応エージェントへ公開し、リソースの参照に加えて作成、管理、更新を扱います。Microsoft の解説では3,500を超えるリソース種類の読み取りを挙げています。エージェントからの要求にも Azure Policy が適用されるため、リージョン、SKU、タグなどの組織ポリシーを既存の管理経路と共通にできます。

### 応用シナリオ：障害の調査から復旧判断

アプリの応答時間が悪化した場合、Monitor の Health models で構成要素と依存関係を確認し、SRE Agent に関連する構成変更とテレメトリの調査を依頼します。Teams に調査結果を共有し、影響範囲と対処案を担当者が確認してから必要な操作を承認する運用を検討できます。調査権限と変更権限を分け、変更履歴と復旧手順を残します。

### 効果と導入時の制約

製品ブログは Ecolab における事例として、Health models による問題発見の30%早期化、SRE Agent による根本原因特定の60%高速化などを紹介しています。これは同社が報告した個別の運用条件下の結果であり、他組織の効果を保証しません。運用データのアクセス範囲、権限、承認、監査、Preview 機能とマルチクラウドの対応範囲を確認してから適用します。

## 提供状況・注意点

Monitor の自然言語機能と Health models は GA。Spaces、Custom skills、Workload Center の今回の拡張、SRE Agent の上記新機能は Preview。利用するデータの範囲、実行権限、承認境界を個別に確認します。

## 参考リンク

- [Book of News: Azure agentic operations](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-expands-agentic-operations-with-new-monitoring-ai-capabilities)
- [Azure Infrastructure ブログ: Agentic operations](https://techcommunity.microsoft.com/blog/azureinfrastructureblog/advancing-agentic-operations-on-azure-at-ignite-2026/4573831)
- [Azure Monitor ブログ: Ignite 2026](https://techcommunity.microsoft.com/blog/AzureObservabilityBlog/whats-new-in-azure-monitor-at-ignite-2026/4573974)
