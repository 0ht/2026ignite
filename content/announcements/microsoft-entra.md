---
id: microsoft-entra
title: Microsoft Entra
summary: ローカルエージェントと Autopilot に Agent ID を適用する機能を Preview で追加。Microsoft MCP Server for Enterprise と Agentic traffic acquisition は一般提供。MCP Firewall、条件付きアクセスのポリシー計画、テナント横断の構成管理、強い本人確認、バックアップ・復旧をそれぞれ Preview で拡張します。
content_type: announcement
topic: security
tags: [security, agents, governance]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-entra-expands-secure-identity-and-access-for-agentic-ai-era
  - https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id
---

## 概要

人とエージェントの ID、端末、ネットワークへのアクセスを整理し、エージェントの行為を人の操作と区別して管理する拡張です。

## 主な発表

- GitHub Copilot CLI と Claude Code から始めるローカルエージェントの Agent ID、および Autopilot のクラウドエージェント ID を拡張します。
- Microsoft MCP Server for Enterprise は権限に沿った Entra データのアクセスを提供。Global Secure Access はエージェントの通信を把握し、MCP のツール、リソース、プロンプトなどの制御を追加します。
- 条件付きアクセスのポリシー計画、強い資格情報、テナント横断の構成管理、Backup and Recovery Premium などで ID 基盤を強化します。

## 詳細

### エージェントに識別可能な ID を付与
Agent ID for discovered local agents は GitHub Copilot CLI と Claude Code から始め、検出したローカルエージェントへ Agent ID を割り当てます。Microsoft cloud agents に対する Agent ID は Autopilot を対象とし、人の ID とエージェントの操作を区別してリソースへのアクセスを保護します。

### MCP とネットワークアクセスを管理
Microsoft MCP Server for Enterprise は Entra データへ自然言語でアクセスするための権限管理されたインターフェースです。Global Secure Access はエージェントの通信を取得し、ローカルエージェント、接続先、MCP サーバーの可視性を広げます。MCP Firewall はサーバー、ツール、リソース、プロンプト、プロトコル、トランスポートへのアクセス制御を提供する計画です。

### ID 基盤の復旧性と一貫性
Conditional Access policy plans はアクセス意図を一度定義して複数の ID に制御を適用します。High assurance credentials は登録、特権アクセス、回復などの段階で本人確認を強化し、Backup and Recovery Premium は30日間のバックアップ保持と Microsoft 365 Backup との統合を追加します。これらの新機能は Preview として発表され、対象機能別に提供条件を確認します。

### ローカルエージェントの認証と ID ライフサイクル

2026年12月8日更新の Microsoft Learn は Agent ID 自体を GA、ローカルエージェントの認証を Preview と説明しています。端末上のエージェントを OAuth パブリッククライアントとして扱い、認可コードフローと PKCE で利用者がサインインし、保護されたサービスへ委任アクセスできます。クライアント資格情報を端末に保存・提示する構成を前提としません。

Agent ID のブループリントは、テナントごとに単一または複数のエージェント ID を作る Preview のインスタンスモードを持ちます。Learn はモード設定を変更できないものとして説明しているため、共有 ID か個別 ID かを登録前に決めます。所有者やスポンサーの異動・退職時の引き継ぎもライフサイクル管理に含めます。

### 応用シナリオ：エージェントの業務データ接続

開発者のローカルエージェントが MCP サーバー経由で業務データを参照する場合、利用者の委任アクセス、エージェントを識別する ID、サーバー側の権限を組み合わせます。管理者は ID とアクセス範囲、通信経路、条件付きアクセスを確認し、利用終了時に権限を見直します。自律実行と利用者代理の実行は異なるアクセス条件を検討します。

### 導入時の注意

エージェントの登録、MCP Firewall、ネットワーク制御はそれぞれ別の機能と提供段階です。接続先サービスがトークンを正しく検証すること、利用者の同意や必要な権限が満たされること、ログの閲覧範囲を確認します。Agent ID の GA と個別の Preview 機能は区別して導入します。

## 提供状況・注意点

Microsoft MCP Server for Enterprise と Agentic traffic acquisition は GA。上記の新しい Agent ID、MCP Firewall、ローカルエージェントのネットワーク制御、ポリシー計画や復旧の拡張は Preview。

今回発表した追加機能の提供段階を記載しています。既存機能の状況、対象ライセンス、エージェントの対応範囲は個別に確認してください。

## 参考リンク

- [Book of News: Microsoft Entra](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-entra-expands-secure-identity-and-access-for-agentic-ai-era)
- [Microsoft Learn: Agent ID の最新機能と提供状況](https://learn.microsoft.com/en-us/entra/agent-id/whats-new-agent-id)
- [Microsoft Learn: ローカルエージェントの認証](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent)
