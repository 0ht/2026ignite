---
id: azure-cosmos-db
title: Azure Cosmos DB
summary: Shell、Rust SDK、Semantic reranker、全文検索のスコア取得、Azure Backup が一般提供。開発ツール、検索品質、独立したバックアップを強化します。VS Code 拡張の AI 支援データモデラーは Preview で、パーティションキーやコンテナー構成の設計を支援します。
content_type: announcement
topic: data
tags: [azure, data, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-cosmos-db-improves-development-retrieval-and-data-protection
  - https://devblogs.microsoft.com/cosmosdb/improve-search-relevance-with-semantic-reranking-and-bm25-score-projection-in-azure-cosmos-db/
  - https://devblogs.microsoft.com/cosmosdb/whats-new-azure-cosmos-db-ignite-2026/
---

## 概要

Cosmos DB は開発時のデータ設計、検索時の関連性、本番データの保護をそれぞれ更新します。開発と運用で使う機能を横断した発表です。

## 主な発表

- Shell を VS Code と Azure portal で利用し、対話的なクエリや管理、MCP 連携による AI 支援を行います。Rust SDK も追加します。
- Semantic reranker は検索結果候補を意味と文脈で並べ替えます。全文検索では FuzzyBM25 のスコアをアプリに返せます。
- Azure Backup は保管庫ベースの独立した保護層として、バックアップポリシー、保持、監視、復旧をまとめます。

## 詳細

### 開発とアプリ設計
Azure Cosmos DB Shell は VS Code と Azure portal でリソースの調査、クエリ、データ管理を行う GA 機能で、MCP 統合による AI 支援ワークフローにも対応します。Rust SDK も GA となり、ネイティブクライアントで分散アプリケーションを構築できます。VS Code 拡張の AI-assisted data modeler は、パーティションキーやコンテナー構成の設計を Preview で支援します。

### 検索結果と関連性
Semantic reranker は候補結果をクエリと内容の意味に基づいて並べ替え、検索の関連性を高めます。全文検索では FuzzyBM25 のスコアをアプリケーションから利用できるようにし、独自の検索体験を構築する際の判断材料を提供します。これらの検索機能は GA として発表されています。

### 本番データの保護
Azure Backup for Azure Cosmos DB は独立した Vault ベースの保護レイヤーを提供し、集中ポリシー、監視、保持、復旧を扱います。検索・開発支援の追加と、アプリケーションのデータ保護を別々に評価し、対象リージョンやバックアップの保持要件を確認します。

### 再ランキングを検索パイプラインに組み込む

製品ブログによると、まずベクトル検索、全文検索、またはハイブリッド検索で候補文書を取得し、次に質問と候補を Semantic reranker に渡して関連度順に並べ替えます。設定には NoSQL アカウントでの有効化、呼び出し元の Microsoft Entra ID と対応する RBAC ロールなどが必要です。再ランキングは推論呼び出しを追加するため、検索品質の改善と遅延・費用を実際の質問で比較します。

全文検索のスコアを結果に含める機能は、並び順だけでなく関連度をアプリ側で確認し、閾値調整や検索結果の調査に使います。スコアは検索方式とデータに依存するため、異なる検索条件で同じ閾値をそのまま使わず評価します。

### 応用シナリオ：社内ナレッジの RAG

問い合わせに関連する候補を全文・ベクトル検索で集め、再ランキング後の上位文書を回答生成の根拠に使う構成を検討できます。評価用の質問と正解文書を用意して、再ランキング前後の関連性、応答時間、推論費用を比較します。候補の取得漏れやアクセス権の不備は並べ替えだけでは解消しないため、取得対象と認可も別に確認します。

### バックアップと復元

Azure Backup の保管庫内のバックアップは元の Cosmos DB アカウントから独立した保護層として説明されています。ネイティブの継続的バックアップと併用して、集中管理や長期保持の要件を評価し、実際に復元テストを行います。保持期間、復元先、対象 API・リージョン、追加料金は利用環境ごとに確認します。

## 提供状況・注意点

上記の Shell、Rust SDK、検索、Backup は GA。AI 支援データモデラーと VS Code 拡張の関連機能は Preview。検索方式やバックアップの選択は、利用中の構成における対応状況を確認します。

## 参考リンク

- [Book of News: Azure Cosmos DB](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-cosmos-db-improves-development-retrieval-and-data-protection)
- [Cosmos DB ブログ: Semantic reranker と全文検索スコア](https://devblogs.microsoft.com/cosmosdb/improve-search-relevance-with-semantic-reranking-and-bm25-score-projection-in-azure-cosmos-db/)
- [Cosmos DB ブログ: Ignite 2026 の更新](https://devblogs.microsoft.com/cosmosdb/whats-new-azure-cosmos-db-ignite-2026/)
