---
id: copilot-autopilot
title: Copilot Autopilot
summary: 利用者から毎回指示を受ける方式を広げ、スレッドのフォロー、定期業務、継続的なプロジェクト作業を担う個人用エージェントを Frontier 向けに展開開始。テナント内に固有の ID、メモリ、ツールを持ち、管理者がアクセスを制限し、エージェント自身の操作として監査できます。
content_type: announcement
topic: copilot
tags: [copilot, agents, governance]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#autopilot-is-rolling-out-to-frontier-customers
  - https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/
---

## 概要

Autopilot は組織のテナント内で継続して働く個人用エージェントです。依頼を一度処理して終了する使い方に加え、会話の追跡や定期的な作業を引き受けます。

## 主な発表

- Teams のチャネルやグループチャットで本人の Autopilot をメンションし、情報の確認や対応可能な操作を依頼できます。
- 固有の Microsoft Entra Agent ID と担当マネージャーを持ち、サインインと操作をエージェント名義で記録します。
- Work IQ による組織の文脈を使い、管理者はアクセス範囲の設定や停止を行えます。重要な操作で本人に確認する運用を組み込めます。

## 詳細

### 継続して仕事を引き受ける
Autopilot は Teams のチャネルやグループチャットで本人のエージェントを呼び出し、会話の流れを追った情報確認や作業を支援します。定期的な業務や継続的なプロジェクト作業も対象とし、利用者が毎回同じ背景や依頼を入力する手間を減らします。

### 個人の文脈と企業統制
各 Autopilot はテナント内に固有の Microsoft Entra Agent ID とメモリ、ツールを持ち、Work IQ から本人の仕事に関する文脈を得ます。担当マネージャーを置き、操作とサインインをエージェント自身の ID で記録することで、人の操作との区別や監査を支援します。

### 操作の境界
管理者はエージェントのアクセス範囲を制御し、停止できます。機微な操作では本人の承認を求める運用を組み込みます。継続実行を有効にする際は、所有者、実行可能な操作、承認条件、利用量と支出上限を明確にします。

## 提供状況・注意点

Frontier プログラムで展開開始。利用可否、展開時期、許可する操作はテナントの設定と参加条件を確認してください。継続実行の導入では、所有者、実行範囲、承認が必要な操作、支出上限を先に定義します。

## 参考リンク

- [Book of News: Autopilot](https://news.microsoft.com/events/ignite/2026/book-of-news/#autopilot-is-rolling-out-to-frontier-customers)
- [ID と管理方法を含む Copilot 公式ブログ](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
