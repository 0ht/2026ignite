---
id: agent-365-finops
title: Agent 365 FinOps・Business Analytics
summary: AI の利用額と成果を結び付ける FinOps 機能を拡張。Cost Management で消費の内訳、支出ポリシー、上限、アラートを管理し、Business Analytics で成功率や満足度などを確認します。Cost Management は Preview、Business Analytics は Frontier で提供し、12 月以降の拡張も予定しています。
content_type: announcement
topic: security
tags: [agents, governance, copilot]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#agent-365-turns-ai-spend-into-business-value-with-finops-for-ai
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#new-microsoft-agent-365-capabilities-help-maximize-value-of-ai-investments
  - https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/
  - https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits
  - https://learn.microsoft.com/en-us/microsoft-agent-365/overview
---

## 概要

AI の費用管理を上限設定から業務価値の評価へ広げます。利用者、モデル、エージェント、サービスの消費を把握し、投資先を判断する情報を IT と業務部門へ提供します。

## 主な発表

- Cost Management は Copilot Cowork、Code、GitHub Copilot CLI、Copilot Studio、Managed Runtime、Autopilot、Work IQ APIs などの従量課金を対象に拡大します。
- 支出ポリシー、上限、アラートを設定し、Fabric で独自の配賦やレポートを作成します。費用予測や自然言語による分析も発表しました。
- Business Analytics は成功率、ユーザー満足度、支援された作業時間などの指標で成果を確認し、費用対効果を分析します。

## 詳細

### 消費を見える化し、予算を管理する
Cost Management は Copilot Cowork、Copilot Code、GitHub Copilot CLI、Copilot Studio、Copilot Managed Runtime、Autopilot、Work IQ API などの使用量ベースの料金を対象にします。管理者は利用状況を分析し、支出ポリシー、上限、アラートを設定できます。Fabric で独自の費用配賦やレポートを作成し、部門やサービスの視点で投資を検討できます。

### 支出予測と利用者へのガイダンス
発表された予測機能は、過去の消費や設定に基づく見込みを示し、支出が予算に近づいた場合の判断を支援します。自然言語による分析は、利用状況や費用の内訳を質問して確認する入口になります。利用者やエージェントの支出ポリシー、上限、通知を組み合わせ、コスト管理を日常の運用に組み込みます。

### 費用を成果と結び付ける
Business Analytics は AI 投資を成功率、ユーザー満足度、支援された作業時間などの成果指標と並べて可視化します。追加予定の Microsoft 製・他社製エージェントの分析や業務責任者への委任により、IT の消費管理から業務部門の価値評価までをつなぎます。分析に利用できるライセンスとデータ範囲は、サービス別に確認が必要です。

### 支出ポリシーを設定する手順

Microsoft Learn では、管理センターの **Copilot > Cost Management** で、対象ユーザー・グループ、利用するサービス、月次上限、通知、課金方法を設定します。Identity ベースのポリシーは、対象サービスを利用する人やグループに適用します。リソースを対象にするポリシーは別の構成です。初期の従量課金設定と既定ポリシーの有効化、管理者ロールの確認が前提になります。

既定では新たに対応したサービスをポリシーに自動追加する設定が有効です。自動的に対象を広げたくない場合は無効化し、追加時に利用可否と上限を確認します。月次上限に到達すると、対象サービスへのアクセスは月末まで制限され、翌月1日にクレジットがリセットされます。支出ポリシーは上限の制御であり、クレジットを利用者に予約・割り当てる機能ではありません。[支出ポリシーの管理](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits)。

### 複数ポリシーと部門配賦

同じサービスで利用者が複数のポリシーに属する場合、まず利用者別の上限が最も高いポリシー、同値なら全体上限が最も高いポリシー、それも同値なら作成日時が新しいポリシーが選ばれます。設定は複数ポリシー間で合算されず、上限到達後に別のポリシーへ自動で切り替わりません。月の途中でグループを移動しても、それまでの消費は新しいポリシーの判定に引き継がれます。課金管理者は対応する課金方法をポリシー単位で選択し、部門別の請求構成を検討できます。

### 応用シナリオ：部門別の試行から投資判断へ

営業部門の Cowork 利用を試す場合、対象グループ、許可するサービス、利用者別とポリシー全体の上限、管理者と利用者への通知を設定します。月次利用量と支出に加え、業務責任者が成功率や処理時間などの成果指標を確認し、次の投資を判断します。対応モデルを選ぶテンプレートは Microsoft Learn 上では Cowork 向けの機能であり、他サービスにも同様に適用できると想定せず確認します。

### 費用・成果の解釈に関する注意

Copilot Credits は対応サービスの従量課金の単位です。利用状況が把握できることと、すべての費用や業務成果を自動計測できることは別です。サービスごとの請求方法、対象範囲、業務上の成果指標の測定方法を確認し、ライセンス、Azure 利用料なども含めて投資を評価します。ポリシーの最低額や推奨額は変わり得るため、設定時の管理画面と最新の Learn を参照します。

## 提供状況・注意点

Cost Management は Preview。予測・推奨などは 2026 年 11 月の Frontier 提供、Business Analytics は Frontier で提供としています。Microsoft 製・他社製エージェントの価値分析と業務責任者への委任は 12 月に拡張する予定です。

Book of News は Microsoft サービスの分析にテナント内の Microsoft 365 Copilot ライセンス一件以上、他社サービスの分析に Agent 365 ライセンスが必要と説明しています。各費用と成果指標の取得条件も確認してください。

## 参考リンク

- [Book of News: Agent 365 FinOps](https://news.microsoft.com/events/ignite/2026/book-of-news/#agent-365-turns-ai-spend-into-business-value-with-finops-for-ai)
- [Book of News: Agent 365 の投資効果](https://news.microsoft.com/events/ignite/2026/book-of-news/#new-microsoft-agent-365-capabilities-help-maximize-value-of-ai-investments)
- [基調講演録の Agent 365 説明](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)
- [Microsoft Learn: Copilot Credits の支出ポリシー](https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits)
- [Microsoft Learn: Agent 365 の管理・費用分析](https://learn.microsoft.com/en-us/microsoft-agent-365/overview)
