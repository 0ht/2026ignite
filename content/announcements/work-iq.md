---
id: work-iq
title: Work IQ
summary: Microsoft 365 の文脈をエージェントへ供給し、長時間のタスクや他エージェントとの連携へ拡張。Retrieve、業務アプリとの接続、会議中の文脈を強化します。Listen、メモリ、Office 作成・編集、操作承認には個別の提供条件があり、公式の総覧と詳細ブログで記載に差がある項目を確認する必要があります。
content_type: announcement
topic: iq
tags: [iq, copilot, agents, governance]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#work-iq-expands-context-actions-and-controls-for-copilot-and-agents
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
  - https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219
---

## 概要

Work IQ はメール、会議、チャット、ファイル、人の関係を、既存のアクセス権を守りながらエージェントへ供給します。今回の発表は情報取得に加え、業務を実行し、イベントを起点に継続するための拡張です。

## 主な発表

- Retrieve は権限を反映した Microsoft 365 コンテンツと接続先のデータを取得。長時間のタスクと agent-to-agent 連携も強化します。
- Listen はメッセージや業務イベントに反応する仕組みです。メモリと Office 文書の作成・編集も追加します。
- 詳細ブログは WorkIQ.Read と WorkIQ.Act、テナント側の上限とエージェントごとのポリシーを説明。許可・ブロック・人への確認で操作範囲を制御します。

## 詳細

### コンテキスト取得から業務実行へ
Work IQ Retrieve は Microsoft 365 と業務アプリの情報を、既存のアクセス権を反映して取得します。エージェント間連携や長時間タスクにより、複数の手順をまたぐ作業を継続できます。会議中に関連する情報を使う機能も発表され、仕事の流れに応じた文脈提供を広げます。

### イベントとメモリ
Listen は新しいメッセージや業務イベントなどを起点に、利用者から毎回依頼される前にエージェントが反応する仕組みです。Memory は有用なユーザー・組織の文脈を複数の体験で再利用し、Office のコンテンツ作成・編集は情報取得を実際の成果物づくりへつなぎます。

### 権限とポリシーを適用
WorkIQ.Read と WorkIQ.Act は、情報の読み取りと操作を分けて制御する基盤です。テナント全体の上限やエージェント単位のポリシーで操作を許可・ブロックし、必要な場合は人の承認を求めます。公開資料間で提供段階の記載に差があるため、各機能と接続先アプリのテナント上の状態を確認してください。

### 業務データを横断して扱う

Work IQ の製品ブログは Microsoft 365 のメール、会議、チャット、ファイルに加え、Dynamics 365 の CRM、ERP、Power Platform のデータを組み合わせる構成を説明しています。Teams のリアルタイムトランスクリプトを使えば会議進行中の内容も文脈として扱えます。SharePoint 向けツールはリスト、ライブラリ、承認、バージョン管理など60を超える操作を提供すると説明されています。ERP は同ブログで Preview です。

### 管理者とメーカーの責任分界

管理者がテナント全体の操作上限を設定し、個々のエージェントのポリシーはその上限内で範囲を狭めます。Agent 365 に登録されたエージェントでは、メーカーがポリシーを提案し、管理者が承認または拒否し、Work IQ は各呼び出しをエージェントの ID とポリシーに照らします。たとえば読み取りと更新は許可し、削除は禁止する上限を定められます。モデルへの指示だけでアクセス制御を担う構成にしないことが重要です。

### 応用シナリオ：営業会議後のフォロー

会議の決定事項、関連するメール、CRM の案件を権限に沿って取得し、担当者と未完了事項を整理する営業エージェントを想定します。更新権限が認められた範囲で CRM の変更案を準備し、人の承認を求めるポリシーを適用します。Listen の利用を検討する場合は、イベントの対象範囲、重複処理、通知先、承認が得られなかった場合の扱いを設計します。これは公開機能に基づく応用例です。

### 信頼できない入力と権限

公式ブログは、エージェントが受け取る前のコンテンツを、ツール権限を持たない分離モデルで無害な内容に変換し、プロンプトインジェクションへの対策を支援する仕組みを説明しています。変換や出所情報だけで安全性が保証されるわけではないため、元データの権限、操作単位のポリシー、承認、監査と組み合わせます。利用者やエージェントが権限を持たない情報は取得できない前提で、権限の異なる利用者を用いてテストします。

## 提供状況・注意点

Microsoft IQ の総合ブログでは Retrieve、会議中の文脈、長時間タスクなどを GA、Listen・Memory・Office 作成編集・人の承認を伴うポリシーを Public Preview としています。

公式資料間に差があります。総合ブログは OpenAI と Anthropic のプラグインを GA と記載しますが、11 月 30 日更新の Work IQ 詳細ブログは ChatGPT のプラグインを提供中、Anthropic と Gemini を「coming soon」としています。業務アプリも総合ブログは GA とする一方、詳細ブログでは ERP を Preview と記載しています。

ここではこれらの差を保持します。Anthropic 連携、ERP、メモリ、Office 操作の導入可否は、個別の公式ドキュメントとテナント上の提供状態を確認してください。

## 参考リンク

- [Work IQ 詳細ブログ、11 月 30 日更新](https://techcommunity.microsoft.com/blog/microsoft_365blog/whats-new-in-work-iq-at-ignite-2026-agents-that-get-work-done/4572219)
- [Microsoft IQ 総合ブログ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- [Book of News: Work IQ](https://news.microsoft.com/events/ignite/2026/book-of-news/#work-iq-expands-context-actions-and-controls-for-copilot-and-agents)
