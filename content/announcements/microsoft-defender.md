---
id: microsoft-defender
title: Microsoft Defender・Sentinel
summary: Integrated SOC の中核機能は一般提供。Windows 上の対象ローカル AI エージェントに対する実行時保護は Book of News で GA、2026年11月20日更新の Learn で Preview と記載されています。SIEM 全機能、90 日の Defender データ保持、Vulnerability shielding、ゼロデイ・新興脅威の表示は Preview です。
content_type: announcement
topic: security
tags: [security, agents, windows]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#integrated-security-operations-center-now-generally-available-vulnerability-shielding-in-preview
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-defender-extends-runtime-protection-for-local-ai-agents
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-threat-intelligence-adds-zero-day-and-emerging-threat-insights
  - https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview
  - https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection
---

## 概要

SIEM と脅威保護を統合する SOC 基盤と、端末上で動く AI エージェントの保護を更新します。エージェントが読む情報に埋め込まれた悪意ある指示も、実行時保護の対象にします。

## 主な発表

- Integrated SOC の中核機能を GA とし、人とエージェントが共通の情報を使って調査・対応する基盤にします。
- Claude Code、GitHub Copilot CLI・app、対応する VS Code 拡張などへ agent-native runtime protection を提供。一部の他のアプリはネットワーク経由の保護を対象にします。
- Vulnerability shielding は進行中の攻撃に対し、既知の脆弱性があるシステムへ一時的な制御を適用し、恒久的な修正までの時間を確保します。

## 詳細

### 人とエージェントの SOC 基盤
Integrated Security Operations Center は SIEM と脅威保護をまとめ、担当者とエージェントが環境全体を同じ基盤で確認・調査・対応できる構成です。SOC チームは複数のセキュリティ信号をまたいで状況を把握し、調査と対策の流れをつなぎます。中核機能の GA と、SIEM 全機能・90 日のデータ保持の Preview を区別します。

### ローカルエージェントの実行時保護
Defender は Windows 上の対応ローカルエージェントの呼び出しを検査し、読み込んだコンテンツに隠された悪意ある指示による不適切な操作を検出・制御します。Agent-native protection は Claude Code、GitHub Copilot CLI、Copilot app と対応する VS Code 拡張を対象とし、別のアプリはネットワークベースの保護対象として発表されました。Audit または Block を選び、Defender for Endpoint P2 の条件を確認します。

### 攻撃中の保護と脅威情報
Vulnerability shielding は未修正の既知脆弱性を狙う攻撃に対し、対象システムへ一時的な制御を適用し、恒久修正までの時間を確保します。Threat Intelligence のゼロデイ・新興脅威ビューは、業界・地域別の情報、通知、脅威保護プレイブックによるカバレッジ確認をまとめます。いずれも Preview 機能として発表されました。

### 実行時保護の仕組みと運用

Microsoft Learn は、対応エージェントのイベントインターフェースを使う agent-native inspection と、対応するエージェント・モデル間通信を検査する network inspection の二方式を説明しています。Audit は操作を続行して検出を記録し、Block は対応する検査ポイントで脅威を阻止します。まず Audit で検出精度を確認してから Block を導入する方法を Microsoft は推奨しています。

例えば開発エージェントが取得した文書に、環境変数ファイルを外部送信する指示が隠れている場合、検出結果を SOC が調査し、関連アラートと操作履歴を確認します。ネットワーク検査は証明書ピン留めや HTTP/3 を使うエージェントに対応していません。対応アプリ、バージョン、検査ポイントは [サポートマトリックス](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix)で確認します。

### 証拠収集と既知の制約

プロンプト証拠収集を有効にすると、プロンプトとツール呼び出し・引数が無編集のままクラウドへ送信され、アラートにも表示される場合があります。プライバシー、データ取り扱い、アラートの閲覧権限と保持期間を事前に確認します。収集を無効にすると、その内容に依存する検出は制限されます。

2026年11月20日更新の Learn は Preview の既知の問題として、Audit 時でもアラート名に blocked と表示される場合を挙げています。また Claude Code では、Block モードでツール応答後のブロックが報告されても、その応答の処理が継続する場合があります。アラート名だけで阻止を判断せず、端末のモードと実際の操作を調査します。

## 提供状況・注意点

Book of News は Integrated SOC の中核機能と対象ローカルエージェントの保護を GA と記載しています。一方、2026年11月20日更新の実行時保護の Learn は Preview と記載しています。対象と時点を含め最新の提供状態を確認してください。SIEM 機能全体、90 日のデータ保持、Shielding、ゼロデイ・新興脅威の新しい表示は Preview。

ローカルエージェントの保護は Windows と対象アプリの条件があり、Defender for Endpoint P2 向けとしています。Audit と Block のモード、対象アプリごとの保護方式を確認してください。

## 参考リンク

- [Book of News: Integrated SOC と Vulnerability shielding](https://news.microsoft.com/events/ignite/2026/book-of-news/#integrated-security-operations-center-now-generally-available-vulnerability-shielding-in-preview)
- [Book of News: ローカル AI エージェントの実行時保護](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-defender-extends-runtime-protection-for-local-ai-agents)
- [Book of News: Threat Intelligence](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-threat-intelligence-adds-zero-day-and-emerging-threat-insights)
- [Microsoft Learn: AI エージェントの実行時保護と既知の問題](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-runtime-protection-overview)
- [Microsoft Learn: 実行時保護の構成](https://learn.microsoft.com/en-us/defender-endpoint/configure-ai-agent-runtime-protection)
