---
id: brksp599
title: "BRKSP599: Avoid common pitfalls in Azure landing zone deployment"
summary: "Azure ランディングゾーンの導入で生じるガバナンス、ID、ネットワーク、ポリシー、運用体制の課題を事例から整理します。"
content_type: session
topic: sessions
tags: [catalog]
last_verified: "2026-11-24"
official_sources:
  - "https://ignite.microsoft.com/en-US/sessions/1787854983103001toAj-1791588158423001COgN?source=sessions"
---
<!-- Manually curated session; catalog refresh keeps this article. -->

## セッション情報

| 項目 | 内容 |
| --- | --- |
| セッションコード | BRKSP599 |
| 登壇者 | Greg Inks, Joe Ponder, Gokul Raghuraman |
| トピック | Security |
| 配信形式 | Online |

## 概要

Azure ランディングゾーンの導入で生じるガバナンス、ID、ネットワーク、ポリシー、運用体制の課題を事例から整理します。

## キーポイント

- 公式字幕と17枚のスライド本文から確認できる主題は、設計図が正しくても、移行や運用の現実に設計時の前提が合わなくなるとランディングゾーンの問題が表面化する、という点です。
- 移行とセキュリティ基準: 新しい基準で既存アプリが動かなくなる事例を挙げ、必須の拒否設定、期限・担当者を明確にした例外、監査から始める段階的導入をリスクに応じて使い分ける。
- ネットワーク容量: 過去に割り当てたIP範囲をそのまま移すのではなく、実使用量と将来需要を調べて再設計し、移行中の共存状態も計画に含める。

## 詳細

公式字幕と17枚のスライド本文から確認できる主題は、設計図が正しくても、移行や運用の現実に設計時の前提が合わなくなるとランディングゾーンの問題が表面化する、という点です。

- **移行とセキュリティ基準:** 新しい基準で既存アプリが動かなくなる事例を挙げ、必須の拒否設定、期限・担当者を明確にした例外、監査から始める段階的導入をリスクに応じて使い分ける。
- **ネットワーク容量:** 過去に割り当てたIP範囲をそのまま移すのではなく、実使用量と将来需要を調べて再設計し、移行中の共存状態も計画に含める。
- **ポリシーのライフサイクル:** ポリシーを本番コードとして扱い、所有者、スコープ、テスト、段階的な適用、ロールバック、例外の期限を管理する。
- **運用の責任分界:** 各チームの構成要素が正常でも、チーム間の引き継ぎや全体の観測性が欠けると障害対応が長引く。意思決定権を持つ担当者とエンドツーエンドの責任分担を定め、基盤を継続的に投資・改善する「製品」として運用する。
- **AIエージェントの運用:** エージェントに任せる前に、望ましい状態と権限を明文化し、隔離環境で診断・提案から試す。承認、監査、ロールバックを整え、実績に応じて自律性を広げる。

## 確認範囲・注意点

確認した資料: Microsoft公式VTT字幕（全編）と、公式PPTX全17枚から抽出したスライド本文。動画自体の視聴、映像・スライドの視覚的な確認、図表・画像の読み取りは行っていません。したがって内容要約は字幕と抽出テキストに基づきます。公式Transcriptの配信先は有効なDOCXとして読み取れず、要約には使用していません。

## 開催枠・動画・資料

| 開始日時 | 公式ページ | 動画 | 資料 |
| --- | --- | --- | --- |
| 2026-11-20 02:00–02:45 JST | [公式詳細](https://ignite.microsoft.com/en-US/sessions/1787854983103001toAj-1791588158423001COgN?source=sessions) | [動画](https://medius.microsoft.com/Embed/video-nc/839b5063-1068-4058-82c4-dffa4940d988) / [字幕](https://medius.microsoft.com/video/asset/Caption/839b5063-1068-4058-82c4-dffa4940d988) | [スライド](https://medius.microsoft.com/video/asset/PPT/839b5063-1068-4058-82c4-dffa4940d988) |

## 参考リンク

- [公式セッション詳細](https://ignite.microsoft.com/en-US/sessions/1787854983103001toAj-1791588158423001COgN?source=sessions)
- [公式字幕](https://medius.microsoft.com/video/asset/Caption/839b5063-1068-4058-82c4-dffa4940d988)
- [公式スライド](https://medius.microsoft.com/video/asset/PPT/839b5063-1068-4058-82c4-dffa4940d988)
