---
product-area: documents
navigation-topic: approvals
title: Workfront Fusionのシナリオを更新して、レビューと承認を統合
description: 従来のWorkfront Proofing上に構築されたWorkfront Fusion シナリオは、Adobeクラウドストレージと統一されたレビューおよび承認の導入に伴い、インベントリの作成、分類、修復が行われます。
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 1%
---
# Workfront Fusionのシナリオを更新して、レビューと承認を統合

組織がAdobe クラウドストレージに移行する場合、一部のWorkfront Fusion シナリオでは、Adobe クラウドストレージを使用するプロジェクトを操作するためにアップデートが必要になります。 Workfront Proofを使用するシナリオ、プロジェクトを作成するシナリオ、またはドキュメントを操作するシナリオは、影響を受ける可能性が最も高くなります。 従来のWorkfront ストレージ上のプロジェクトでのみ動作するシナリオは、現在と同じように動作し続けます。

Fusion migration assessment skillは、Adobe Workfront Fusion MCP サーバーを通じてシナリオを読み取り、変更が必要なシナリオと次に行うべきことを示します。 Claude、ChatGPT、Copilotなど、サポートされているAI エージェント型プラットフォームで使用します。

シナリオで使用するプロジェクトのグループに対して、Workfront管理者がAdobe クラウドストレージをオンにする前に、評価を実行します。 これにより、最初に影響を受けるシナリオを更新する時間を確保できます。

組織がAdobe クラウドストレージに移行する際の変更点の概要については、[Adobe クラウドストレージ上のWorkfrontへの移行](/help/quicksilver/review-and-approve-work/workfront-storage.md)を参照してください。

## 前提条件

このスキルを使用する前に、以下を行う必要があります。

* Adobe Workfront Fusion MCP サーバーを使用して、Adobe Workfront FusionをAI エージェント型プラットフォームに接続します。 詳しくは、Workfront Fusion ドキュメントの「[Adobe Workfront Fusion MCP サーバーの設定](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)」を参照してください。
* アクティブなAdobe Workfront Fusion ライセンスと、レビューするFusion組織へのアクセス権を持っている。
* レビューするシナリオへのアクセス権を付与するFusion ユーザーの役割とチームの役割を持っている。
* Claude、ChatGPT、Copilotなどのスキルをサポートする、MCP対応のAI エージェント型プラットフォームにアクセスできる。

>[!IMPORTANT]
>
>スキルはシナリオを読み取るだけです。 作成、実行、更新、削除はありません。


## スキルのインストール

AI エージェント型プラットフォームにスキルを1回インストールしてから、新しい会話を開始して使用します。

* **クロード**: カスタマイズ/スキルでスキルファイルをアップロードします。 詳しくは、Claude ドキュメントの「[Claudeでスキルを使用する](https://support.claude.com/en/articles/12512180-use-skills)」を参照してください。
* **ChatGPT**: プラグイン/スキルでスキルをアップロードします。 詳しくは、ChatGPT ドキュメントの[ChatGPTのスキル &#x200B;](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)を参照してください。
* **Copilot**: Copilot エージェントまたはワークスペースにスキルを追加します。 詳しくは、次の記事を参照してください。
  * [既存のスキルを担当者に追加する](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing) （Microsoft Copilot Studio ドキュメント）
  * [GitHub Copilot ドキュメントのGitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)のエージェントスキルの追加

スキルがインストールされていることを確認するには、エージェントに利用可能なスキルのリストを依頼します。

## このスキルで可能なこと

スキルをインストールしたら、エージェントに自然言語でシナリオを確認するように依頼します。 このスキルを使用して、以下を行うことができます。

* **単一のシナリオをレビューします。** シナリオが影響を受けるかどうかを確認し、その理由と解決方法を知ることができます。 1つのシナリオから始めることをお勧めします。
* **すべてのシナリオを確認します。** シナリオをグループ化するための要約を提供し、シナリオプランニングに必要な労力を明らかにします。
* **Workfront Proofを使用するシナリオを検索します。** これらのシナリオは、再構築が必要な可能性が最も高いシナリオです。
* **次の手順を明確にする。** 影響を受ける各シナリオについて、スキルは、更新、再構築、または承認テンプレートなどのネイティブ機能に置き換えるかどうかを説明します。
* **新しいシナリオを作成するときに確認します。** 今後作成するシナリオを確認し、Adobe クラウドストレージと統一されたレビューと承認で動作することを確認します。

### サンプルプロンプト

* *Fusion migration assessment skillを使用して、アクティブなシナリオを確認し、Adobe クラウドストレージに移行する前に変更が必要なシナリオを教えてください。*
* *Workfront Proofを使用しているシナリオはどれですか？*
* *このシナリオは、Adobe クラウドストレージプロジェクトと連携する前に何が必要ですか？*

複数のFusion組織にアクセスできる場合は、会話中に組織を切り替えることができます。 担当者に組織のリストを依頼してから、レビューする組織に切り替えるように依頼します。 例：_マーケティングオペレーション組織に切り替える_。

シナリオを再構築する場合は、Adobe Workfront Unified Review and Approvals コネクタを使用することをお勧めします。 詳しくは、Workfront Fusion ドキュメントの[Adobe Workfront Unified Review and Approvals modules](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules)を参照してください。

>[!NOTE]
>
>スキルがシナリオの次のステップを決定できない場合があります。 その場合は、Workfront カスタマーサポートにお問い合わせください。 Fusion移行評価スキルを使用したことを伝え、そのシナリオにスキルの結果を含めます。

## スキルをダウンロード

[Fusion移行評価スキルのダウンロード](assets/fusion-acs-ura-migration.zip)

## 関連する記事

* [Adobe Workfront Fusion MCP サーバーの設定](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Adobe クラウドストレージ上のWorkfrontへの移行](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [統一されたレビューと承認の概要](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [レビューと承認の統合を始める](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
