---
id: azure-chaos-studio
title: Azure Chaos Studio
summary: Workspaces と AKS 拡張が一般提供。可用性ゾーンの停止やデータベースのフェールオーバーなどの障害シナリオを再利用し、アプリの復旧能力を検証します。AKS 拡張は実験実行に必要な権限を減らし、Kubernetes Pod への制御された障害注入を支援します。
content_type: announcement
topic: azure
tags: [azure]
last_verified: "2026-11-20"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-chaos-studio-workspaces-aks-extension-now-generally-available
---

## 概要

Chaos Studio は意図的に障害を発生させ、アプリが想定どおりに応答・復旧するかを確かめるサービスです。今回、実験の整理と AKS での実施を扱いやすくします。

## 主な発表

- Workspaces は対象リソースをまとめ、ゾーン喪失や DB のフェールオーバーといった再利用可能なシナリオで実験を構成します。
- AKS 拡張は Pod への障害注入に対応し、実験を実行するための権限を減らします。
- 同じ実験を繰り返し、アプリ変更後も回復性を確認する使い方を想定しています。

## 詳細

### 再利用できる復旧テスト
Chaos Studio Workspaces では、検証対象のリソースをまとめ、可用性ゾーンの停止やデータベースのフェールオーバーなど、現実的な障害を模したシナリオを繰り返し実行できます。テスト条件を再利用することで、アプリケーションの復旧動作を継続的に検証し、変更後にも同じシナリオで比較できます。

### AKS 上のワークロードを検証
Azure Chaos Studio の AKS 拡張は、Kubernetes Pod に制御された障害を発生させ、アプリケーションがどのように応答・復旧するかを観察します。実験に必要な権限を減らした設計により、クラスター内の復旧テストをより限定された権限で実施できます。

### 導入時に確認する点
Workspaces と AKS 拡張はいずれも GA です。障害注入は意図的に稼働へ影響を与えるため、対象リソース、実行条件、監視体制、復旧手順を定めたうえで、影響範囲を管理できる環境からテストを始めます。

## 提供状況・注意点

Workspaces と AKS 拡張は GA。実験の対象範囲、停止条件、権限、業務への影響を事前に設定してください。実験の実行と復旧の確認を含む運用設計が必要です。

## 参考リンク

- [Book of News: Azure Chaos Studio](https://news.microsoft.com/events/ignite/2026/book-of-news/#azure-chaos-studio-workspaces-aks-extension-now-generally-available)
