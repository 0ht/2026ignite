---
id: azure-ai-infrastructure
title: Azure AI 基盤・AKS
summary: Foundry のオープンウェイトモデルやエージェントを自社の AKS クラスターへ展開する機能を Preview で発表。Agent Grid、VM レベルで隔離する Agent Sandbox、Azure 外のサーバーを使う Flex nodes も追加します。機密コンピューティングは複数 GPU、コンテナー、共同分析の保護を拡張します。
content_type: announcement
topic: azure
tags: [azure, foundry, agents, security]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-infrastructure-foundation-for-production-ai-applications-and-agents
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-expands-confidential-computing-for-protecting-highly-sensitive-data
---

## 概要

マネージドな Foundry の開発体験を保ちながら、インフラや配置先を組織側で選ぶための機能群です。既存の AKS のセキュリティポリシーと管理を利用する構成を示しています。

## 主な発表

- Foundry から既存の AKS へ対応モデルとエージェントを展開。GPU、リージョン、データ所在地を要件に合わせて選びます。
- Agent Grid はエージェント・モデル・ツール・Azure サービス間の操作へ共通ポリシーを適用。Agent Sandbox extension はエージェント生成コードを VM レベルで隔離し、Flex nodes は Azure 外のサーバーへクラスターを拡張します。
- 機密コンピューティングには VR72 複数 GPU、Azure Confidential Enclaves、AKS Kata CoCo、Azure Confidential Clean Room を追加します。

## 詳細

### Foundry から AKS へ同じ流れで展開
Microsoft Foundry で試したオープンウェイトモデルやエージェントを、顧客管理の Azure Kubernetes Service クラスターへ展開する仕組みをプレビューします。チームは既存のインフラ、セキュリティポリシー、ガバナンスを使いながら、コスト、遅延、データ所在地に応じて GPU とリージョンを選べます。Foundry はセットアップを担い、実験から本番まで一貫した開発体験を目指します。

### エージェントを動かすインフラ
Agent Grid はエージェント、モデル、ツール、Azure サービス間の通信に中央ポリシーを適用します。Agent Sandbox extension for AKS はエージェントが生成したコードを VM レベルで隔離し、Flex nodes は Azure 外のサーバーを同じ AKS クラスターに加えます。Cobalt 200 VM はモデル周辺の CPU 処理を担う選択肢です。

### 機密性と選択肢
機密コンピューティングでは、複数 GPU にまたがる保護、より小さな信頼境界を持つ Enclaves と confidential containers、複数組織が生データを共有せず分析する Confidential Clean Room をプレビューします。vLLM、Ray、Kubernetes などのオープンソース技術も活用し、基盤や運用要件に合わせた構成を可能にします。

## 提供状況・注意点

ここに記載した新しい AKS・隔離・機密コンピューティング機能は Preview。Cobalt 200 VM は別の発表として GA です。

対応するモデル、GPU、リージョン、信頼境界は機能ごとに確認してください。Clean Room は複数組織のデータ分析を対象とし、Agent Sandbox のコード実行隔離とは保護する対象が異なります。

## 参考リンク

- [Book of News: Azure AI infrastructure](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-infrastructure-foundation-for-production-ai-applications-and-agents)
- [Book of News: Azure confidential computing](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-expands-confidential-computing-for-protecting-highly-sensitive-data)
