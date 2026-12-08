---
id: windows-365
title: Windows 365・Windows 365 for Agents
summary: Direct Stream の改善と接続の信頼度に応じたリダイレクト制御が一般提供。エージェント向けには常時利用する Cloud PC、オンプレミスへの Agent ID アクセス、Foundry からの接続を段階的に追加します。管理アシスタントと Windows MAM は Preview、GPU の新しい配信機能と Foundry MCP は翌年の Preview を予定します。
content_type: announcement
topic: windows
tags: [windows, agents, foundry, governance]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#new-capabilities-in-windows-365-across-direct-stream-windows-365-admin-assistant-and-more
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#windows-365-for-agents-scales-to-microsoft-foundry-introduces-persistent-cloud-pcs
  - https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006
---

## 概要

人向けの Cloud PC の品質・管理と、API を持たない業務アプリを操作するエージェントの作業環境を拡張します。

## 主な発表

- Direct Stream は接続の回復性とマルチメディア品質を改善。Context-based redirections は接続の信頼度でクリップボードやドライブなどの利用を変えます。
- Windows 365 admin assistant は Intune 内で端末の状態、原因調査、トラブル対応を支援。Windows MAM は管理対象外の Windows 端末から接続する Windows App の保護を対象とします。
- Windows 365 for Agents は Copilot credits の対象となり、Agent ID によるオンプレミスへのアクセス、永続的な Cloud PC、Foundry 接続を拡張します。

## 詳細

### 人向け Cloud PC の接続と管理
Direct Stream は可変ネットワークでも接続を維持し、高品質なマルチメディア体験を提供します。Context-based redirections は Entra authentication context に応じてクリップボード、ドライブ、プリンター、USB のリダイレクトを許可・制限します。Windows 365 admin assistant は Intune で Cloud PC の健全性、問題の原因、対応手順を調べる管理者を支援します。

### エージェントのコンピューター利用
Windows 365 for Agents は Copilot Studio の Standard harness で computer-use tool として利用できます。Copilot Credits を共通の従量課金に使い、Windows 365 Cloud PC 上で API のない業務アプリをエージェントが操作するシナリオを支援します。Entra Agent ID を使ったオンプレミスアプリへのアクセスも Preview で提供します。

### 常時稼働と Foundry 連携
Frontier Preview の永続 Cloud PC は個人用エージェントを常時利用できる環境にし、長時間の業務プロセスを支援します。Foundry 用 MCP、Copilot harness 対応、NVIDIA と連携する GPU Cloud PC の高品質ストリーミングは今後の Preview として発表されました。Cloud PC の構成、接続先、課金の提供段階をそれぞれ確認します。

### エージェント用 Cloud PC の使い分け

Windows 365 for Agents は、画面操作を通じて既存の Windows アプリを使うエージェントに管理対象の作業環境を提供します。Ignite の製品ブログは、Copilot Studio の Standard harness における computer-use tool、Agent ID を使うオンプレミスアプリへの Preview アクセス、長時間プロセス向けの永続 Cloud PC の Frontier private preview を別々に説明しています。Foundry からの MCP 接続は2027年初めの限定 Preview を予定しています。

たとえば API のない業務アプリへの入力を自動化する場合、エージェント用 ID に必要なアクセスだけを付与し、操作対象、承認、監査、例外時の引き継ぎを設計します。既存アプリの画面変更や認証、タイムアウトが自動操作に影響するため、本番前に実際の業務フローで検証します。Copilot Credits の利用条件、上限と課金はテナントの設定を確認します。

### 管理者と利用者の保護

Intune の Windows 365 admin assistant は、まず接続の問題について複数の信号を調査し、原因候補と対応を提案する Public Preview です。GA の監視・レポート基盤と併用して接続状況や利用者・デバイスの構成を確認します。担当者は提案を環境と照合し、操作の権限と影響を確認して対処します。

接続時の認証コンテキストに応じてクリップボードやドライブなどのリダイレクトを制限できます。Windows App の Windows 向け MAM は Public Preview です。製品ブログは出力保護を GA、入力保護を Preview として区別しています。利用端末、接続クライアント、アプリ保護ポリシーを組み合わせて動作を確認します。

## 提供状況・注意点

| 機能 | 発表時点の状況 |
| --- | --- |
| 基本の Direct Stream 改善、接続別リダイレクト、対応 Cloud PC のローカルモデル実行 | GA |
| Admin assistant、Windows MAM、Agent ID のオンプレミス接続 | Preview |
| エージェント向け永続 Cloud PC | Frontier の Preview |
| Copilot Studio の Microsoft Copilot harness 対応 | 2026 年 12 月に Preview 予定 |
| Foundry 用 MCP、NVIDIA と改善する GPU 配信 | 2027 年初めに Preview 予定 |

Standard harness の computer-use tool と、今後の別 harness・Foundry 対応を分けて確認してください。Cloud PC の構成、接続先、課金の条件も個別に確認します。

## 参考リンク

- [Book of News: Windows 365](https://news.microsoft.com/events/ignite/2026/book-of-news/#new-capabilities-in-windows-365-across-direct-stream-windows-365-admin-assistant-and-more)
- [Book of News: Windows 365 for Agents](https://news.microsoft.com/events/ignite/2026/book-of-news/#windows-365-for-agents-scales-to-microsoft-foundry-introduces-persistent-cloud-pcs)
- [Windows IT Pro ブログ: Ignite 2026 の Windows 365](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006)
- [Microsoft Learn: Agent のオンプレミスアクセス](https://learn.microsoft.com/windows-365/agents/onpremise-access-agents)
- [Microsoft Learn: Windows 365 admin assistant](https://learn.microsoft.com/windows-365/enterprise/admin-assistant)
