---
user-type: administrator
product-area: system-administration;setup
title: 審査担当者を依頼
description: 事前構築済みのAI コラボレーターであるリクエストレビュアーが、リクエストに欠けている情報、不明確な情報、一貫性のない情報をどのようにチェックするかをご確認ください。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 5%
---
# 審査担当者を依頼

<div class="preview">このページに記載されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

リクエストレビュアーは、AI共同作業者が事前に構築した機能で、リクエストの詳細、カスタムフォーム、添付ファイルを確認して、情報が見つからない、不明確な、一貫性のない情報を確認します。 フィードバックを投稿したり、ユーザーの承認にもとづいて変更を加えたりします。

事前構築済みのAI コラボレーターについて詳しくは、[事前構築済みのAI コラボレーターの設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)を参照してください。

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
   <td><p>リクエストレビュアーを設定するには、[!UICONTROL システム管理者]またはグループ管理者でなければなりません。</p><p>リクエストレビュアーを使用するために特定のアクセスレベルは必要ありません。</p></td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

* Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。
* リクエストレビュアーで使用される操作を実行するには、十分なCX Enterprise Coworker クレジットが必要です。

## リクエストレビュアーの設定

{{step-1-to-setup}}

1. 左側のナビゲーションで、**AI Collaborators**&#x200B;をクリックします。
1. 画面の右上隅にある「**新しい共同作業者**」をクリックします。
1. **共同作業者を追加** ページの&#x200B;**Adobe Native Collaborators**&#x200B;で、**審査担当者を依頼**&#x200B;をクリックします。
1. 「**AI Collaborator Name**」フィールドに、共同作業者の名前を入力します。 これは、タスクで使用可能な担当者のリストに表示される名前です。
1. 「**AI共同作業者の説明**」フィールドに、共同作業者の目的または実行するアクションの説明を入力します。
1. 「**アクセスレベル**」フィールドで、この共同作業者のアクセスレベルを選択します。 このアクセスレベルは、共同作業者の機能を制御し、アクセスレベルはユーザーの機能を制御するのと同じように制御します。
1. （オプション）「**グループ**」フィールドで、共同作業者が関連付けるグループを選択します。

   >[!NOTE]
   >
   >グループ管理者の場合、このフィールドには管理者であるグループのみが表示されます。 グループ管理者は、少なくとも1つのグループを選択する必要があります。

1. **トリガー**&#x200B;領域で、共同作業者が割り当てられたタスクまたは問題をいつ開始するかを確認します。 デフォルトでは、共同作業者は割り当てられ、作業を開始する準備ができたときに開始されます。 これを変更するには、**Edit** アイコンをクリックし、トリガーを選択します。 詳細については、**これらのトリガーの仕組み**&#x200B;をクリックしてください。
1. 「**保存**」をクリックします。

   >[!NOTE]
   >
   >リクエストレビュアーに外部プラットフォームの資格情報を指定する必要はありません。 オンにすると、プロビジョニングに約30秒かかります。 共同作業者の準備が整うまで、スピナーが表示されます。

共同作業者の追加ページとその他の種類の共同作業者について詳しくは、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

## リクエストレビュアーの使用

リクエストレビュアーがリクエストを確認するには：

1. 確認したいリクエストに移動します。
1. リクエストレビュアーをリクエストに割り当てます。 共同作業者の割り当てについて詳しくは、[作業担当者の使用](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)を参照してください。

   リクエストレビュアーは、その結果をリクエストの&#x200B;**更新**&#x200B;領域に投稿します。 検索結果には、一致しない情報や見つからない情報が表示されます。
1. （オプション）「**更新**」エリアにある審査担当者のメッセージに返信します。

   リクエストレビュアーは、返信に応じてリクエストを更新します。
