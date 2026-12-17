---
user-type: administrator
product-area: system-administration;setup
title: 事前定義済みのAI共同作業者の設定
description: Adobe Workfront管理者は、ユーザーがタスクとイシューに割り当てることができる作業担当者として、リクエストレビュアーなどのAdobeから事前構築済みのAI共同作業者を設定できます。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 5%
---
# 事前定義済みのAI共同作業者の設定

<div class="preview">このページで強調表示されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

## 概要

事前定義済みのAI共同作業者は、Adobeの既製の作業エージェントで、欠落している情報のリクエストの確認など、特定の作業を行うように設定されています。 Adobe Native Work Agentsとして利用できるため、外部プラットフォームでエージェントを設定したり、外部プラットフォームの資格情報を提供したりする必要はありません。

作業エージェントを設定する際に、エージェントのソースとして事前定義済みの共同作業者を選択します。 次に、作業エージェントに名前を付け、アクセスレベルを設定し、実行できるアクションを選択します。 ユーザーは、設定された作業エージェントを、他の作業エージェントを割り当てるのと同じ方法で、タスクまたはイシューに割り当てます。 ユーザーは、エージェントが事前に構築された共同作業者であることを知る必要はありません。

Work Agentsおよびその他のAI コラボレーターの種類について詳しくは、[AI コラボレーターの設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md)を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] パッケージ</td> 
   <td><p>Select、Prime、Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] ライセンス</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td>[!UICONTROL システム管理者]またはグループ管理者</td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## 前提条件

Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。

## 事前定義済みAI コラボレーターの設定

### 本番環境において

Work Agentを設定する際に、事前構築済みのAI Collaboratorを設定します。 **エージェントのオリジンを選択**&#x200B;領域で、**Adobe Native**&#x200B;を選択し、次のリストから使用する事前定義済みの共同作業者を選択します。

完全な手順については、[実稼動環境での作業エージェントの設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront)を参照してください。

### プレビュー環境で

<div class="preview">

**コラボレーターを追加** ページから事前構築済みのAI コラボレーターを有効にします。 **Adobe Native Collaborators**&#x200B;で、**レビューアーを依頼**&#x200B;または&#x200B;**CX Enterprise Coworker**&#x200B;など、設定する共同作業者をクリックします。 一部の事前構築済みの共同作業者は、**すぐに使用できる**&#x200B;の下にリストされ、切り替えスイッチを使用してオンにします。

詳細とトリガー領域の手順については、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

</div>

共同作業者を設定した後、ユーザーはそれをタスクまたはイシューに割り当てることができます。 詳しくは、[作業担当者の使用](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)を参照してください。

## 利用可能な事前定義済みのAI共同作業者

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe CX Enterprise Coworkerを使用して作業リクエストを処理します。

詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。

### 審査担当者を依頼 {#request-reviewer}

リクエストレビュー担当者は、リクエストの詳細、カスタムフォーム、添付ファイルを確認し、情報が不足しているか、一貫性がないかを確認します。 フィードバックを投稿したり、ユーザーの承認にもとづいて変更を加えたりします。

詳しくは、[審査担当者の依頼](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md)を参照してください。

>[!NOTE]
>
>ルールの作成時にリクエストレビュアーをルーティングルールに割り当てることはできますが、後で割り当てることはできません。

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## すぐに使えるAI コラボレーター

<div class="preview">

次のAI コラボレーターを使用する準備が整いました。 **共同作業者を追加** ページの&#x200B;**使用する準備ができました** エリアで、使用する共同作業者の切り替えスイッチをオンにします。

### コンテキストサマライザー {#context-summarizer}

コンテキストサマライザーは、Workfront計画レコードへの変更を要約し、そのレコードの接続されたプロジェクトに要約を投稿します。 コンテンツが散在しないようにすることで、簡単な情報が下流に流れるようにします。 レコードマネージャーやプロジェクトマネージャーは、レポートを作成することなく、プロジェクトチームを最新の状態に保つことができます。

要件：Workfront プロジェクトとWorkfront計画プロジェクトは、計画レコードに接続する必要があります。 実行するには、コンテキストサマライザーをトリガーする必要があります。

詳しくは、[&#x200B; コンテキストサマライザー](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md)を参照してください。

### 制作スペシャリスト {#production-specialist}

プロダクションスペシャリストは、必要なあらゆるサイズの画像を作成するので、デザイナーが手動でサイズを変更する必要はありません。 アップロードした画像のサイズは、タスクの説明の仕様に合わせて変更されます。

要件：ユーザーは、実稼動スペシャリストをタスクまたはイシューに割り当てる必要があります。

詳しくは、[実稼動スペシャリスト &#x200B;](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md)を参照してください。

### バージョン比較機能 {#version-comparer}

バージョン比較ツールは、1つのドキュメントのふたつのバージョンを比較し、プロジェクトチームが手作業で違いを見つけるのではなく、より迅速にコンテンツを移動できるようにします。 最新のドキュメントのバージョンと以前のバージョンを比較し、コメントと変更の概要を示します。

要件：ドキュメントには複数のバージョンが必要です。

詳しくは、[&#x200B; バージョン比較](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md)を参照してください。

### メタデータマネージャー {#metadata-manager}

メタデータマネージャーは、マーケティング部門が、プロセスの後半ではなく、作業中にドキュメントを検索、タグ付け、ラベル付けするのに役立ちます。 検索可能な画像メタデータを提案し、ユーザーの承認後に適用します。

要件：ドキュメントをアップロードするときにメタデータマネージャーを使用できます。 ユーザーはツールバーからトリガーする必要があります。

詳しくは、[&#x200B; メタデータマネージャー](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md)を参照してください。

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
