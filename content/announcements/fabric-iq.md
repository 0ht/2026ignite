---
id: fabric-iq
title: Fabric IQ
summary: OneLake のデータ、Power BI セマンティックモデルの指標、オントロジーの業務上の意味をアプリやエージェントへ提供。Copilot の Power BI モデル参照を広げ、Excel、GitHub Copilot、ChatGPT、Claude 向けの機能を発表しました。統合全体の説明と個別機能の提供段階を区別して導入を判断します。
content_type: announcement
topic: iq
tags: [iq, fabric, data, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#bring-trusted-business-context-to-more-experiences-with-fabric-iq
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
  - https://learn.microsoft.com/en-us/fabric/iq/connectors/foundry-fabric-iq
---

## 概要

Fabric IQ はデータの値と、業務で使う指標やエンティティの意味をまとめて供給します。アプリごとに異なる売上定義を作る代わりに、管理されたセマンティックモデルと文脈を再利用する構成です。

## 主な発表

- Microsoft Copilot で Power BI セマンティックモデルを参照します。
- Excel の Edit with Copilot から管理されたモデルへ質問し、Fabric 接続のピボットテーブルを作成する機能を発表。
- GitHub Copilot のオントロジー参照、ChatGPT・Claude のコネクター、Fabric apps 内の対話体験へ利用を広げます。

## 詳細

### 指標と業務上の意味を共有
Fabric IQ は OneLake のデータと、Power BI セマンティックモデルに定義された指標やエンティティの意味をアプリ・エージェントから利用できるようにします。組織で管理した売上や顧客の定義を再利用し、エージェントごとに異なる数値や業務用語を使う状況を抑えます。

### Copilot と開発ツールへ接続
Copilot は Power BI セマンティックモデルを参照して、管理されたデータに基づく回答を生成します。Excel の Edit with Copilot は自然言語の質問からモデルを参照し、Fabric 接続のピボットテーブルを作成します。GitHub Copilot はオントロジーを使う開発体験、ChatGPT と Claude は Fabric データへ接続するコネクターを追加します。

### アプリケーションへ展開
Fabric apps の対話型体験を通じて、アプリ利用者が Fabric のデータや業務コンテキストを使えるようにします。統合全体の発表と個々の機能の GA・Preview は一致しない場合があるため、対象ユーザー、接続要件、提供リージョンを機能ごとに確認します。

### Foundry からセマンティックモデルを利用

2026年12月1日更新の Microsoft Learn は、Foundry エージェントの Fabric IQ (OneLake Catalog) ツールを使い、Power BI セマンティックモデルのメジャー、階層、業務ロジックに基づいて質問に答える Preview の手順を説明しています。Foundry プロジェクトとモデル配置、接続作成者の Foundry Project Manager ロール、実行に参加する ID の Foundry User ロール、対応するライセンスとモデルへのアクセスが必要です。

接続には Entra ID と既存の Fabric 権限が使われ、Power BI の行レベル・オブジェクトレベルのセキュリティが適用されます。カタログにはデータエージェントやオントロジーも表示されますが、種類ごとに接続方法と実行時の動作が異なります。カタログに見えることと、そのツールで利用できることは個別に確認します。

### 応用シナリオ：共通の売上指標で回答

部署別売上について期間とフィルターを明示して質問し、管理済みモデルのメジャーから回答させる構成を検討できます。担当者は回答を元モデルの値と照合し、異なる権限の利用者で RLS・OLS が適用されるか試験します。モデルの定義、粒度、データ更新時刻が回答の解釈に影響します。

### 接続とデータ取り扱いの注意

上記の Foundry 向けセマンティックモデル接続は読み取り専用で、Power BI ダッシュボード、ページ分割レポート、Power BI アプリを対象としていません。Learn はこの接続のネットワークをパブリックアクセスのみと記載し、処理先のモデルやツールによりデータが Azure コンプライアンス境界外へ送られる場合があると注意しています。データ所在地、契約条件、ネットワーク要件を導入前に確認します。

## 提供状況・注意点

Copilot の Power BI セマンティックモデル参照は GA。Excel、GitHub Copilot のオントロジー、ChatGPT・Claude コネクターは Preview と記載しています。

Book of News の冒頭は複数の統合をまとめて GA と説明しますが、同じ節の個別機能には Preview が含まれます。Microsoft IQ 総合ブログも Fabric data agents の Copilot 統合は GA 予定、Fabric apps への対話体験は Preview としています。機能ごとの条件を優先して確認してください。

## 参考リンク

- [Book of News: Fabric IQ](https://news.microsoft.com/events/ignite/2026/book-of-news/#bring-trusted-business-context-to-more-experiences-with-fabric-iq)
- [機能ごとの提供段階を説明する Microsoft IQ ブログ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- [Microsoft Learn: Foundry で Fabric IQ のセマンティックモデルを使う](https://learn.microsoft.com/en-us/fabric/iq/connectors/foundry-fabric-iq)
