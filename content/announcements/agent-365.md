---
id: agent-365
title: Microsoft Agent 365
summary: エージェントの活動、用途、ツールを管理する機能を拡張。Microsoft 製・Microsoft 基盤上のエージェントの基礎的な利用状況と、プラグイン・スキル管理が一般提供となります。Dynamic Agent Risk、MCP ゲートウェイ連携、ローカル・シャドーエージェント管理は Preview。Action center は 12 月の Private Preview を予定します。
content_type: announcement
topic: security
tags: [agents, governance, security]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#dynamic-agent-risk-within-agent-365-in-preview
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#management-insights-now-default-for-microsoft-agents
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-agent-365-expands-governance-for-agents-and-their-tools
  - https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753
  - https://learn.microsoft.com/en-us/microsoft-agent-365/overview
---

## 概要

Agent 365 はエージェントの一覧、利用状況、管理、セキュリティを結び付けます。今回の発表は管理の対象を、プラグイン、スキル、MCP ツール、端末上のエージェントまで広げる内容です。

## 主な発表

- Microsoft 基盤上の対象エージェントについて、ユーザー、活動、セッション、例外率、実行時間などの基礎的な可視性を拡大します。
- 管理センターでプラグインとスキルの利用者・グループを指定。MCP ゲートウェイのツールと依存関係も扱います。
- Dynamic Agent Risk は ID、アクセス、データ、端末、クラウド、ネットワークなどの信号を統合。Action center は所有者が不在のエージェントや非稼働の対象を確認する入口になります。

## 詳細

### 利用状況の基礎可視性
管理センターと Viva Insights では、対象となる Microsoft 製エージェントについて、利用者、セッション、実行時間、例外率などの情報を確認できます。これにより、管理者はどのエージェントが使われ、どの程度運用されているかを把握し、高度な管理やセキュリティが必要な範囲を見つけられます。

### エージェントとツールを統制する
Action center は所有者のいないエージェントや使われていないエージェントをまとめ、棚卸しや整理を支援します。Agent Map の業務用途・タスク分類は、似た仕事をするエージェントの把握や統合判断に役立ちます。管理者は Copilot と Cowork のプラグイン・スキルをユーザーやグループ単位で管理でき、MCP サーバーとツールの利用状況・依存関係も可視化できます。

### 変化するリスクを評価する
Dynamic Agent Risk は ID、アクセス、データ、端末、クラウド、ネットワークの信号を組み合わせ、エージェントが取る行動や環境の変化に合わせてリスクを更新します。パートナーのセキュリティ信号も Sentinel 経由で取り込み、Microsoft が算出する統合評価の証拠として扱う計画です。利用状況の拡大と有料の高度なガバナンス・セキュリティ機能は、別々のライセンス条件で評価します。

### 外部プラットフォームとローカル環境を把握

Connected platforms では対応する外部プラットフォームを接続し、作成元、所有者、使用するツールなどを Agent Registry に集約します。対応するプラットフォームでは、利用状況、実行結果、モデルやツールの呼び出しも確認できます。Microsoft の Ignite ブログは接続手順を案内するウィザードと、対応環境で長期保存の秘密情報を不要にするワークロード ID フェデレーションを Preview として紹介しています。対応状況はプラットフォームごとに異なります。

Defender と Entra Global Secure Access は、端末上のローカルエージェントや MCP 接続の検出情報を Agent 365 に届けます。Defender のローカルエージェント検出は GA、Global Secure Access のネットワーク検出と Agent Registry のシャドー AI 検出は Preview と製品ブログが説明しています。各製品の対象 OS や管理要件も個別に確認します。

### ツールの依存関係と運用

Tools Registry はエージェントが利用するツールや接続先を可視化します。MCP サーバーをブロックする前に、利用中のエージェントと依存するプラグインを確認できます。ツールレジストリ自体は GA、Azure AI Gateway と LiteLLM のゲートウェイ対応は Preview です。エージェント単位の状態とツール単位の管理を組み合わせることで、影響範囲を確認してから制限を適用できます。

### 応用シナリオ：所有者不在と危険な接続先の整理

多数の部門がエージェントを作成している組織では、Registry で所有者、利用状況、接続ツールを把握し、Action center が対象になると予定する所有者不在や非稼働のエージェントを確認します。対象の業務責任者と依存関係を調べてからアクセス停止や所有者変更を行います。実行中の重要業務に影響する可能性があるため、確認・承認・ロールバック手順を先に定める運用例です。

### ライセンスとリスク評価の読み方

Microsoft 製・Microsoft 基盤上の対象エージェントの基礎的な利用情報と、非 Microsoft 製エージェントの詳細情報や高度なセキュリティ・ガバナンスの権利は分けて確認します。Microsoft Learn は Agent 365 をユーザー単位でライセンスする製品と説明し、機能ごとのプランはサービス説明へ案内しています。Dynamic Agent Risk は状況に応じて更新される Preview の評価であり、リスク値だけで機械的に全エージェントを停止せず、信号と業務影響を確認します。

## 提供状況・注意点

| 機能 | 発表時点の状況 |
| --- | --- |
| 対象の Microsoft エージェントの基礎的な利用状況、プラグイン・スキル管理 | GA |
| 用途分類、Dynamic Agent Risk、ゲートウェイ連携、ローカル管理の拡張 | Preview |
| Action center | 2026 年 12 月に Private Preview 予定 |

基礎的な可視化の拡大と、有料の高度な管理・セキュリティ機能を分けます。第三者エージェントの詳細分析や Defender・Purview の高度な機能などは引き続きライセンス条件があります。Viva Insights の対象の agent insights は Copilot ライセンス 50 件以上の割り当て条件も確認してください。

## 参考リンク

- [Book of News: Dynamic Agent Risk](https://news.microsoft.com/events/ignite/2026/book-of-news/#dynamic-agent-risk-within-agent-365-in-preview)
- [Book of News: Management insights](https://news.microsoft.com/events/ignite/2026/book-of-news/#management-insights-now-default-for-microsoft-agents)
- [Book of News: Agent 365 のガバナンス](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-agent-365-expands-governance-for-agents-and-their-tools)
- [Agent 365 チーム: Ignite の管理・セキュリティ機能](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)
- [Microsoft Learn: Agent 365 の概要とライセンス](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
- [Microsoft Learn: Connected platforms](https://learn.microsoft.com/microsoft-agent-365/admin/connected-platforms)
