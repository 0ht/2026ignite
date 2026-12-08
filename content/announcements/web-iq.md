---
id: web-iq
title: Web IQ
summary: 全 Azure 顧客向けに一般提供。Auto と Auto Advanced により複数の Web 情報種別を使った検索や反復検索を簡略化し、Scopes で参照先を制御します。Places と Weather も一般提供、Commerce は Private Preview。モデル内の知識を外部の新しい情報で補う基盤として位置付けています。
content_type: announcement
topic: iq
tags: [iq, agents, azure]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#web-iq-now-generally-available-to-azure-customers
  - https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/
---

## 概要

Web IQ は Web、ニュース、画像、動画などの情報をエージェントとアプリへ供給します。組織内部の文脈を担う IQ と組み合わせ、外部の情報を根拠に回答します。

## 主な発表

- Auto は Web、Images、Videos、News、Places、Weather をまとめて扱います。Auto Advanced は結果を評価し、必要に応じてクエリを修正して再検索します。
- Scopes は URL、ドメイン、サイト、パスを含める・除外する設定を提供します。
- Places と Weather を追加。Commerce は商品 ID、価格、在庫、複数販売者の情報などを構造化して提供する計画です。

## 詳細

### 一つの API で複数の Web 情報を扱う
Auto は Web、Images、Videos、News、Places、Weather をまとめ、エージェントが必要な外部コンテキストを取得する作業を簡略化します。Auto Advanced は初回の検索結果を評価し、足りない場合にクエリを修正して追加検索を行います。開発者は反復検索の流れを個別に実装せずに、複雑な質問への取得を強化できます。

### 参照先を制御する Scopes
Web IQ Scopes は特定の URL、ドメイン、サイト、パスを含めたり除外したりする制御を提供します。組織が信頼する情報源や業務上利用可能なサイトに合わせて、エージェントが参照する Web コンテンツを管理できます。

### 専門データ領域
Places は2億750万件の実世界エンティティを使った位置情報サービスを支援し、Weather は Microsoft の気象情報をエージェントへ提供します。Commerce は400億件を超える商品リストの ID、説明、画像、価格、在庫、販売者別の情報を構造化する計画です。Places と Weather は GA、Commerce は Private Preview です。

## 提供状況・注意点

Web IQ、Auto、Auto Advanced、Scopes、Places、Weather は GA。Commerce は Private Preview。

公式ブログは全 Azure 顧客が待機リストなしで開始できると説明しています。利用料金、対応する情報種別、提供地域、コンテンツの利用条件は導入時に確認してください。

## 参考リンク

- [Book of News: Web IQ](https://news.microsoft.com/events/ignite/2026/book-of-news/#web-iq-now-generally-available-to-azure-customers)
- [Web IQ の提供条件を含む Microsoft IQ ブログ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
