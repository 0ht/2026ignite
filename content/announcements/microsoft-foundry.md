---
id: microsoft-foundry
title: Microsoft Foundry
summary: 本番トレース、評価、Agent optimizer、モデルの追加学習を一つの改善サイクルへ接続。会話全体を評価する Multi-turn evaluation、問題を整理する Insights、Agent optimizer が一般提供となります。専門家による注釈と Managed Training・Programmed Training は Preview として展開します。
content_type: announcement
topic: foundry
tags: [foundry, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#turning-production-experience-into-better-agents
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
  - https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/
  - https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview
---

## 概要

Foundry の発表は、作ったエージェントを本番で観測し、改善案を評価してから採用する継続的改善が中心です。品質、安全性、遅延、コストの基準を先に定め、変更後も同じ基準で比較します。

## 主な発表

- Multi-turn evaluation は会話全体を評価。Insights はハルシネーションやトークン急増などの繰り返す問題をまとめ、調査対象を順位付けします。
- Agent optimizer は設定変更の候補を作成・比較し、チームの評価基準で結果を示します。開発者が採用する変更を選びます。
- Human annotation で専門家の評価や期待回答をトレースへ付与。Managed Training は学習工程を管理し、Programmed Training は独自の教師あり学習・強化学習ループを実行する選択肢です。

## 詳細

### 本番の成果から改善する
Foundry の改善サイクルは、本番トレースを評価へつなぎ、品質、遅延、コスト、安全性などの成功基準で変更候補を比較します。Multi-turn evaluation は会話全体の質を評価し、Insights はハルシネーションやトークン急増などの問題をまとめて優先順位を付けます。

### 設定を評価してから適用
Agent optimizer はエージェント構成の改善案を生成し、評価基準に沿って順位付けします。チームは候補を確認して採用する構成を決めます。人による注釈機能は専門家が評価や期待回答をトレースへ付与し、以後の評価と学習に利用できるようにします。

### 必要に応じてモデルも調整
Managed Training は一般的なカスタマイズ需要に対応する自動化された学習方法です。Programmed Training は教師ありファインチューニングや強化学習の独自ループを実装する AI エンジニア向けで、Foundry が計算資源を管理します。各機能の提供段階、対応モデル、データ条件を分けて確認し、設定変更とモデル学習の結果を同じ評価基準で判断します。

### 本番トレースから改善候補まで

製品チームの Ignite 解説では、まず期待する回答と成功基準を定め、Insights でトレースに繰り返し現れる失敗、ツールの誤用、コスト集中を特定します。次に評価データセットで改善候補と現行版を比較し、採用後の版を次の基準にします。Insights と multi-turn evaluation は GA、Insights の指摘から Optimizer を起動する連携は Preview です。Optimizer が本番エージェントを自動変更することはなく、担当者が比較して採用を決めます。[Foundry 公式ブログ](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/)。

### 評価基準とコストのトレードオフ

人による注釈の Preview では、トレースへ評価、タグ、コメント、期待出力を付け、評価データセットとテストごとのルーブリック作成に活用します。安全性ルーブリックは、禁止行動と許可すべき行動を拒否した場合を別々に扱います。Cost optimization の Preview は、品質基準を満たす安価な設定を候補として探します。これは各リクエストの実行時にモデルを選ぶ Model router とは別の判断です。

Skill optimization の Preview はトレースと既存スキルから変更候補を作り、品質検査と静的セキュリティ検査を経たスキルをバージョン管理します。公式ブログは、スキルの改善では壊れたツール、必要なデータへのアクセス不足、モデル能力の不足は解消できないと注意しています。

### 応用シナリオ：問い合わせエージェントの改善

回答の根拠不足が繰り返される問い合わせ業務を想定します。まず失敗トレースを抽出し、専門家が期待回答と根拠を付けて評価セットにします。現行構成を基準に指示やツール説明の候補を比較し、品質・安全性・遅延・1件当たりの費用を確認してから採用します。変更後は同じ評価セットに加え、未使用の質問でも検証します。これは運用設計例です。

### 運用上の制約

最適化の実行中にはエージェントのツールが呼ばれる場合があります。メール送信やデータ更新などの副作用がある処理は、読み取り専用の権限や隔離したテスト環境で評価します。トレースと注釈には個人情報や業務内容が含まれる可能性があるため、アクセス、保持期間、マスキングを先に設計します。Preview の内容や対応するエージェント種別は導入時に確認します。

## 提供状況・注意点

Multi-turn evaluation、Insights、Agent optimizer は GA。Human annotation、新しい安全性評価サポート、Managed Training と Programmed Training は Book of News で Preview としています。

モデルの学習は対応モデルと利用条件を確認してください。最適化候補の生成と本番への反映は分け、チームが変更を承認してデプロイする構成として説明されています。

## 参考リンク

- [Book of News: Foundry の継続的改善](https://news.microsoft.com/events/ignite/2026/book-of-news/#turning-production-experience-into-better-agents)
- [Microsoft IQ と継続的改善の公式説明](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- [Foundry チーム: Ignite 2026 の機能と提供段階](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/)
- [Microsoft Learn: Agent Optimizer の概要](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-optimizer-overview)
