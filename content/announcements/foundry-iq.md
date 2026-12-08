---
id: foundry-iq
title: Foundry IQ
summary: 文書間のエンティティと関係をたどる Knowledge graphs と、検索計画を反復する Microsoft-Retriever-1 を Preview で発表。SharePoint のインデックス型ナレッジソースは権限を反映して一般提供となります。Serverless は公式総合ブログで 2026 年 12 月の一般提供を予定しています。
content_type: announcement
topic: iq
tags: [iq, foundry, data, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#foundry-iq-brings-unstructured-data-to-applications-and-agents
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
  - https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-sharepoint-indexed
  - https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview
---

## 概要

Foundry IQ は非構造化データをアプリの検索とエージェントの根拠付けに使う仕組みです。キーワード、ベクトル、ハイブリッド検索、セマンティックランキングに、関係をたどる検索を追加します。

## 主な発表

- Knowledge graphs は文書に現れるエンティティと関係をつなぎ、規制から取引先や製品へ影響をたどるような検索を支援します。
- Microsoft-Retriever-1 は検索計画と反復検索を担うモデルとして発表されました。
- SharePoint のインデックス型ナレッジソースは元の権限を反映した検索に対応します。

## 詳細

### 文書の関係を使った検索
Knowledge graphs は文書の中からエンティティとその関係を抽出し、関連する情報を複数の資料にまたがってたどります。たとえば規制文書から影響を受ける製品や取引先へ検索を広げ、単一文書内の語句一致だけでは見つけにくい関係を探索できます。

### 検索を計画し、結果を深める
Microsoft-Retriever-1 はエージェントの検索計画と反復検索を支援するモデルとして発表されました。質問に対する初回の候補で不足する場合に、検索を追加して根拠を集める方式です。SharePoint のインデックス型ナレッジソースは、ユーザーが元データに持つ権限を検索結果にも反映します。

### 提供段階を分けて導入
SharePoint のインデックス型ソースは GA、Knowledge graphs と Microsoft-Retriever-1 は Preview です。Serverless は別のプロビジョニング・料金モデルとして 2026 年 12 月の GA 予定が示されました。検索の機能と課金方式を分け、対象データの権限や検索精度を検証します。

### SharePoint の取り込みと検索の構成

Microsoft Learn によると、インデックス型ソースの作成時にデータソース、文書を分割・必要に応じてベクトル化するスキルセット、インデックス、インデクサーが生成されます。作成したソースをナレッジベースに関連付け、実行時に検索します。SharePoint の内容を検索側に取り込む方式です。一方、Remote SharePoint は検索時に外部 API から取得する Preview 方式で、内容を Foundry IQ に取り込みません。[ソースの種類と違い](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview)を参照してください。

インデックス型では、対応リージョン、SharePoint 側のアプリ登録と委任またはアプリケーション権限、Search の作成権限が必要です。`standard` 抽出を選ぶ場合は対応する Foundry リソースや埋め込みモデルなどの条件も加わります。ソースの選択と抽出設定はナレッジソース側で行い、生成されたリソースを直接編集する代わりに、独自スキーマが必要なら既存 Search インデックスを接続する構成を検討します。[SharePoint 構成手順](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-sharepoint-indexed)。

### 応用シナリオ：契約・規制の横断調査

規制の変更に対し、製品仕様、契約、取引先情報を含む文書群から影響候補と根拠を集める用途を想定します。Knowledge graphs で文書間の関係をたどり、元の文書を引用して担当者が確認します。構築後は、既知の関連文書を使って検索結果と引用を評価し、更新した文書が検索に反映されるまでの時間も監視します。これは発表された機能を組み合わせた導入例であり、特定の正答率を保証するものではありません。

### 権限と規模の制約

SharePoint の権限評価は複製した権限情報の対応範囲に依存します。Microsoft Learn は組織全体向け共有リンクとリンク期限の強制がこの取り込み・権限評価ではサポートされないと説明しています。元の SharePoint と同一の権限挙動を前提にせず、権限の異なる利用者でアクセス結果を確認します。SharePoint グループ権限用の `sharepointSiteUrl` フィールドを使う生成インデックスは、異なるサイト URL が最大5件という制限もあります。複数ソースやナレッジベースへの分割時は、サービス層の上限とユーザー権限の引き継ぎを併せて確認します。

## 提供状況・注意点

Knowledge graphs と Microsoft-Retriever-1 は Preview。SharePoint のインデックス型ソースは GA。

Book of News は新しい Foundry プロジェクトに含む従量課金型のリソースを Preview と説明。Microsoft IQ 総合ブログは Foundry IQ Serverless の GA を 2026 年 12 月に予定しています。検索基盤の提供と、新しい課金・プロビジョニング方式の予定を分けて確認します。

## 参考リンク

- [Book of News: Foundry IQ](https://news.microsoft.com/events/ignite/2026/book-of-news/#foundry-iq-brings-unstructured-data-to-applications-and-agents)
- [Serverless の予定を含む Microsoft IQ 公式ブログ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- [Microsoft Learn: Indexed SharePoint の構成と制約](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-how-to-sharepoint-indexed)
- [Microsoft Learn: Knowledge source の種類](https://learn.microsoft.com/en-us/azure/search/agentic-knowledge-source-overview)
