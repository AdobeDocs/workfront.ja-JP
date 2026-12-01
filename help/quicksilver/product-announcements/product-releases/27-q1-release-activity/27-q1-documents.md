---
title: 2027年第1四半期ドキュメントの機能強化
description: 2027年第1四半期ドキュメントの機能強化
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: a80733494dbf95ddb5a43b70dd02f2ea6a10038d
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 4%
---

# 2027年第1四半期ドキュメントの機能強化

このページでは、2027年第1四半期リリースのプレビュー環境に対するドキュメントの機能強化について説明します。 これらの機能強化は、前述のように本番環境で利用できるようになります。

2027年第1四半期リリースサイクルのこの時点で利用可能なすべての変更のリストについては、[2027年第1四半期リリースの概要](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)を参照してください。

## Adobeのクラウドストレージと統一されたレビューと承認に関するWorkfront Fusionのシナリオを評価

>[!NOTE]
>
>これは、セルフサービスの移行評価ツールです。 Workfrontの機能はリリースされておらず、Workfrontやシナリオは変更されません。


Adobe クラウドストレージと統一されたレビューと承認をサポートするバージョンのWorkfrontに移行する前に、Fusionの移行評価スキルを使用して、どのWorkfront Fusion シナリオで更新が必要かを確認できるようになりました。

このスキルは、Claude、ChatGPT、Copilotなど、サポートされているAI エージェント型プラットフォームで実行され、Adobe Workfront Fusion MCP サーバーを通じてシナリオを読み取ります。 影響を受けるシナリオごとに、変更する必要があるものと次に何をすべきかを説明します。

重要：スキルは移行ツールであり、Workfrontやシナリオに変更はありません。

詳しくは、[統一されたレビューと承認のためのWorkfront Fusion シナリオの更新](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/fusion-remediation-for-unified-approvals.md)を参照してください。

## Adobe Cloud Drive v1.2.0の新機能

>[!NOTE]
>
>プレビュー：2026年11月25日（PT）
>プロダクション高速リリース：2026年11月25日（PT）
>すべての人のための制作：2026年11月25日
>[!BADGE 同時リリース]{type=Neutral}
>[!BADGE Workflow Ultimate]{type=Informative}

Adobe Cloud Drive v1.2.0では、ファイルのアップロード、同期の管理、クラウドコンテンツの操作を行う新しい方法が導入されています。

* **クラウドへのアップロード（ダイレクト アップロード）:** FinderまたはFile Explorerでファイルを右クリックすると、最初にAdobe Cloud Drive フォルダーにコピーすることなく、Adobe クラウドストレージのプロジェクトに直接アップロードできます。 同期アクティビティの「直接アップロード」セクションで進行状況を監視します。
* **同期を一時停止して再開：**&#x200B;遅い接続またはメーター制限付き接続でAdobe Cloud Driveを一時停止してから、準備ができたら再開します。
* **バージョン履歴：** ファイルの保存されたクラウドバージョンを参照し、バージョン名と説明を編集して、以前のバージョンに戻します。
* **ローカルストレージの管理：** ローカルディスクの使用状況を監視し、ストレージ制限を設定し、「このデバイスで常に」とマークされたファイルを表示します。
* **同期アクティビティ：**&#x200B;最近のアップロード、ダウンロード、変更を確認し、同期できなかったアイテムを特定します。
* **Workfrontで開く：** Finder、ファイルエクスプローラー、またはSync ActivityからアイテムのWorkfrontの場所を直接開きます。

詳しくは、[Adobe Cloud Driveの使用](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md)および[Adobe Cloud Driveのトラブルシューティング &#x200B;](/help/quicksilver/documents/adobe-cloud-drive/troubleshoot-adobe-cloud-drive.md)を参照してください。

<!--

## Delegate unified document approvals

>[!NOTE]
>
>Preview: October 29, 2026
>Production fast release: November 12, 2026
>Production for everyone: January 21, 2027

You can now delegate your unified document approvals to another user, who can approve, reject, or mark reviews complete on your behalf during the delegation period. Delegated decisions show both names in the approval workflow, so it's clear who made each decision.

Legacy document and proof approvals remain unsupported.

For more information, see [Delegate approval request](/help/quicksilver/review-and-approve-work/manage-approvals/delegate-approval-requests.md).

-->

<!--

## Consistent review and approval buttons across documents

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

Review and approval buttons now look and work the same everywhere you review documents: My approvals widget in Home, Document summary panel, the Document Details page, and the document preview page.

In addition to a new look and feel, some buttons have new names:

| Previous name | New name |
| --- | --- |
| Open proof | Open viewer |
| Review and approve | Make decision |
| Complete my review | Complete review |
| Open in Frame.io | Open viewer |

For more information, see [Review and approve documents](/help/quicksilver/documents/review-and-approve-documents.md).

-->

<!--

## Turn the Approved with changes decision on or off

>[!NOTE]
>
>Preview: November 5, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

If your organization uses Adobe cloud storage, System Administrators can now turn the "Approved with changes" decision on or off for document approvals. When it's on, reviewers see three decisions (Approved, Approved with changes, and Needs Work) in both the Workfront approval interface and the Frame.io viewer. When it's off, reviewers see only Approved and Needs Work.

The setting lives on the Approval Settings page in Setup, and a live preview on that page shows exactly which decisions reviewers currently see.

For more information, see [Configure the Approved with changes decision](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/manage-document-approvals/configure-approved-with-changes.md).

-->

## 統一されたレビューと承認のメール通知を設定


>[!NOTE]
>
>プレビュー：2026年11月5日（PT）
>プロダクション高速リリース：2026年11月12日（PT）
>すべての人のための制作：2027年1月21日

統合レビューと承認のメール通知を設定できるようになりました。 Workfrontはこれまでも電子メールを送信してきましたが、これまでは設定できていませんでした。 統合承認としてグループ化され、デフォルトでアクティブになっている通知が18件あります。 Workfront管理者は、設定の全員に対して有効化または無効化でき、ユーザーは自分のプロファイルで管理できます。

このアップデートの一環として、これらの通知のメール件名が少し変更されています。 件名は、「あなたの承認は{Document}に必要です」などの結果でリードされるようになりました。 承認の全体的な結果に関する通知は、「最終決定：」で始まります。これにより、個々の承認者の決定と区別することができます。

詳しくは、[システムの全員に対するイベント通知の設定](/help/quicksilver/administration-and-setup/manage-workfront/emails/configure-event-notifications-for-everyone-in-the-system.md)を参照してください。
