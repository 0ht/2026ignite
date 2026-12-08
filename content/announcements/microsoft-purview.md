---
id: microsoft-purview
title: Microsoft Purview
summary: 機密情報の分類・ラベル付け、Copilot の根拠データとプロンプトの保護、Windows 上の AI エージェントへのデータ保護を Preview で拡張。未ラベルの機密ファイルも参照制御の対象にし、添付ファイルやリンクを含めて情報の扱いを管理する方針です。
content_type: announcement
topic: security
tags: [security, governance, copilot, agents]
last_verified: "2026-12-08"
official_sources:
  - https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-purview-helps-accelerate-copilot-deployment-and-secure-agent-interactions
  - https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266
  - https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about
---

## 概要

Copilot と AI エージェントが企業情報を読む・共有する場面へ、機密情報の保護を広げます。ラベルを付ける工程と、アクセスや送信を制御する工程を強化します。

## 主な発表

- 機密情報の分類と自動ラベル付けを改善し、データの変化に合わせた保護の更新を支援します。
- Copilot の grounding（回答の根拠となる参照データ）の保護は、ラベルが付いていない機密ファイルへ拡張。プロンプト内の添付、リンク先ファイル、テキストも対象にします。
- Windows の端末エージェントについて、エージェント単位・グループ単位でアクセスと共有に保護を適用します。

## 詳細

### 分類・ラベルを最新に保つ
Purview の分類と自動ラベル付けは、金融情報、個人情報、機密文書などを高精度で識別し、データの変化に合わせて保護を更新する方向へ拡張します。手作業によるラベル調整を減らしつつ、Copilot やエージェントが情報を利用するときの判断材料を整えます。

### Copilot の根拠とプロンプトを保護
Copilot の Data Loss Prevention は、ラベルが付いていない機密ファイルも回答の根拠として参照されないようにする保護を追加します。プロンプト側では、添付ファイル、リンクされたファイル、入力テキストを含めて評価し、情報の持ち出しを防ぐ制御を広げます。

### Windows 上のエージェントを管理
端末エージェントのデータ保護では、個別のエージェントまたはグループごとに、アクセスや会話・接続先ツールを通じた共有を制御します。今回発表の機能は Preview であり、分類精度、既存ラベルとの関係、保護対象のエージェントとデータ、ライセンスを確認して運用へ適用します。

### 分類の更新と自動ラベル付け

製品ブログは、既存コンテンツのベースラインスキャン後、分類器が更新されたときに再分類する recurring classification refresh を2027年1月の Public Preview 予定としています。新しい機密情報の定義に合わせ、長期間開かれていない文書も見直す用途です。自動ラベル付けの拡張では、SharePoint と OneDrive の最大50万ファイルをテナントごとに1日でラベル付けし、シミュレーションでは最大2,000万件の一致を確認できると説明しています。ライブラリ既定ラベルの保存済みデータへの適用は別途 Preview です。

### Copilot の入力・根拠・端末上の操作

情報が露出する経路を、プロンプトのテキスト、添付・リンクされたファイル、回答の根拠として取得されるデータに分けて保護します。製品ブログでは、未ラベルの文書に含まれる機密情報も検出し、Copilot の根拠としての利用を制限する機能と、添付・リンクファイルを含むプロンプトの保護を2027年1月の Public Preview 予定としています。

Windows 上の対象ローカルエージェントでは、プロンプトやツール呼び出しを通じた機密データの処理を制御し、エージェント単位でポリシーを設定する機能も同時期の Preview 予定です。Agent 365 のリスク評価へ Purview の活動・機密データ接触信号を提供する連携は別の Preview として説明されています。

### 応用シナリオ：未ラベルの財務資料

担当者が Copilot に財務計画を分析させる際、対象ファイルに秘密度ラベルが付いていなくても、対応する機密情報の種類を DLP が検出すれば、ポリシーに従って回答の根拠への利用を制限する例が製品ブログに掲載されています。導入時は、まずシミュレーションで対象件数と誤検知を確認し、保護すべきデータと業務で必要なアクセスを調整します。

### 制約・注意点

Book of News は新しい保護を Preview とまとめていますが、詳細ブログは上記の Copilot・ローカルエージェント保護を2027年1月の Public Preview 予定としています。既存のラベルや DLP の保護と、新たに発表された未ラベル文書向け保護の提供時期を分けて確認します。Copilot の DLP は設定条件によって外部 Web 検索を停止して許可された内部ソースを使う場合と、応答自体を制限する場合があります。ポリシーの場所と条件を [Microsoft Learn](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about) で確認してください。

## 提供状況・注意点

上記の今回の追加機能は Preview。既存の Purview 機能と分けて、対象データ、分類精度、ラベルとの関係、保護対象のエージェント、ライセンスを確認してください。

## 参考リンク

- [Book of News: Microsoft Purview](https://news.microsoft.com/events/ignite/2026/book-of-news/#microsoft-purview-helps-accelerate-copilot-deployment-and-secure-agent-interactions)
- [Microsoft Security ブログ: 分類と Copilot・ローカルエージェントの保護](https://techcommunity.microsoft.com/blog/microsoft-security-blog/secure-the-data-that-fuels-ai-with-microsoft-purview/4573266)
- [Microsoft Learn: Copilot と Cowork の DLP](https://learn.microsoft.com/en-us/purview/dlp-microsoft365-copilot-location-learn-about)
