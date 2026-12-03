---
user-type: administrator
product-area: system-administration;setup
title: 事前定義済みのAI共同作業者の設定
description: Adobe Workfront管理者は、ユーザーがタスクやイシューに割り当てることができる作業担当者として、受注コーディネーターなどのAdobeから事前構築済みのAI共同作業者を設定できます。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '721'
ht-degree: 4%
---
# 事前定義済みのAI共同作業者の設定

<!--
becky check me: Added the Preview notice because this article now has highlighted content for the new Add Collaborator page. Remove the notice and the highlighting when the feature is GA.
-->

<div class="preview">このページで強調表示されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

## 概要

事前定義済みのAI共同作業者は、Adobeの既製の作業エージェントで、欠落している情報のリクエストの確認など、特定の作業を行うように設定されています。 Adobe Native Work Agentsとして利用できるため、外部プラットフォームでエージェントを設定したり、外部プラットフォームの資格情報を提供したりする必要はありません。

作業エージェントを設定する際に、エージェントのソースとして事前定義済みの共同作業者を選択します。 次に、作業エージェントに名前を付け、アクセスレベルを設定し、実行できるアクションを選択します。 ユーザーは、設定された作業エージェントを、他の作業エージェントを割り当てるのと同じ方法で、タスクまたはイシューに割り当てます。 ユーザーは、エージェントが事前に構築された共同作業者であることを知る必要はありません。

Work Agentsおよびその他のAI コラボレーターの種類について詳しくは、[AI コラボレーターの設定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-ai-collaborators.md)を参照してください。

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

Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)を参照してください。

## 事前定義済みAI コラボレーターの設定

### 本番環境において

Work Agentを設定する際に、事前構築済みのAI Collaboratorを設定します。 **エージェントのオリジンを選択**&#x200B;領域で、**Adobe Native**&#x200B;を選択し、次のリストから使用する事前定義済みの共同作業者を選択します。

完全な手順については、[実稼動環境での作業エージェントの設定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-ai-collaborators.md#configure-a-work-agent-in-workfront)を参照してください。

### プレビュー環境で

<div class="preview">

**コラボレーターを追加** ページから事前構築済みのAI コラボレーターを有効にします。 **Adobe Native Collaborators**&#x200B;で、**受注コーディネーター**&#x200B;または&#x200B;**CX Coworker**&#x200B;など、設定する共同作業者をクリックします。 一部の事前構築済みの共同作業者は、**すぐに使用できる**&#x200B;の下にリストされ、切り替えスイッチを使用してオンにします。

詳細とトリガー領域の手順については、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

</div>

共同作業者を設定した後、ユーザーはそれをタスクまたはイシューに割り当てることができます。 詳しくは、[作業担当者の使用](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)を参照してください。

## 利用可能な事前定義済みのAI共同作業者

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Agent Orchestratorを活用したCX Enterprise Coworkerエージェント。

詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)を参照してください。

### 受注コーディネーター {#intake-coordinator}

受注コーディネーターは、欠落、不明確、または一貫性のない情報について、リクエストの詳細、カスタムフォーム、添付ファイルをチェックします。 フィードバックを投稿したり、ユーザーの承認にもとづいて変更を加えたりします。

>[!NOTE]
>
>ルールの作成時に受注コーディネータをルーティング・ルールに割り当てることはできますが、後で割り当てることはできません。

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

コンテキストサマライザーは、キャンペーンを要約し、接続されたプロジェクトに関する更新として概要を投稿します。 コンテンツが散在しないようにすることで、簡単な情報が下流に流れるようにします。 キャンペーンマネージャーやプロジェクトマネージャーは、レポートを作成することなく、プロジェクトチームを最新の状態に保つことができます。

要件：Workfront プロジェクトとWorkfront計画プロジェクトは、計画レコードに接続する必要があります。 実行するには、コンテキストサマライザーをトリガーする必要があります。

### プロダクションスペシャリスト {#production-specialist}

プロダクションスペシャリストは、必要なあらゆるサイズの画像を作成するので、デザイナーが手動でサイズを変更する必要はありません。 タスクリストのサイズに合わせてサイズ変更されたバージョンを作成し、アップロードする前に確認します。

要件：ユーザーは、実稼動スペシャリストをタスクまたはイシューに割り当てる必要があります。

### バージョン比較 {#version-comparer}

バージョン比較ツールは、1つのドキュメントのふたつのバージョンを比較し、プロジェクトチームが手作業で違いを見つけるのではなく、より迅速にコンテンツを移動できるようにします。 変更された内容の簡単な概要をコメントします。

要件：ドキュメントには複数のバージョンが必要です。

### Metadata Manager {#metadata-manager}

メタデータマネージャーは、マーケティング部門が、プロセスの後半ではなく、作業中にドキュメントを検索、タグ付け、ラベル付けするのに役立ちます。 検索可能な画像メタデータを提案し、適用する前に確認します。

要件：ドキュメントをアップロードするときにメタデータマネージャーを使用できます。 ユーザーはツールバーからトリガーする必要があります。

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
