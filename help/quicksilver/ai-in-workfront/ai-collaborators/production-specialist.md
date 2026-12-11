---
user-type: administrator
product-area: system-administration;setup
title: 制作スペシャリスト
description: あらかじめ構築されたAI コラボレーターであるプロダクションスペシャリストが、タスクリストのサイズに合わせて画像のサイズを変更したバージョンをどのように作成するかをご確認ください。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 8%
---
# 制作スペシャリスト

<div class="preview">このページに記載されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

プロダクションスペシャリストは、必要なあらゆるサイズの画像を作成できる事前構築済みのAI コラボレーターなので、デザイナーは手動でサイズを変更する必要はありません。 タスクリストのサイズに合わせてサイズ変更されたバージョンが作成されます。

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
   <td><p>実稼動スペシャリストを設定するには、[!UICONTROL システム管理者]またはグループ管理者でなければなりません。</p><p>実稼動スペシャリストを使用するために特定のアクセスレベルは必要ありません。</p></td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* 実稼動スペシャリストを使用するには、Workfront管理者が実稼動スペシャリストを有効にする必要があります。
* 組織は、新しいドキュメント エクスペリエンスを使用する必要があります。 詳しくは、[Adobe クラウドストレージの概要](/help/quicksilver/review-and-approve-work/esm-overview.md)を参照してください。
* お客様の組織は、Adobe Fireflyの使用権限とAdobe Firefly クレジットを持っている必要があります。
* Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。
* 実稼動スペシャリストが使用するオペレーションを実行するには、十分なCX Enterprise Coworker クレジットが必要です。

## 実稼動スペシャリストの設定

実稼動スペシャリストをオンにするには：

{{step-1-to-setup}}

1. 左側のナビゲーションで、**AI Collaborators**&#x200B;をクリックします。
1. 画面の右上隅にある「**新しい共同作業者**」をクリックします。
1. **コラボレーターを追加** ページの&#x200B;**使用の準備完了**&#x200B;領域で、**実稼動スペシャリスト**&#x200B;の切り替えをオンにします。

共同作業者の追加ページについて詳しくは、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

## 実稼動スペシャリストの使用

プロダクションスペシャリストが1つ以上の画像のサイズ変更されたバージョンを作成するには：

1. タスクを作成します。
1. タスクの&#x200B;**説明** フィールドに、各画像のディメンションと、実稼動スペシャリストが必要とするその他の詳細を入力します。
1. タスクの&#x200B;**ドキュメント**&#x200B;領域で、サイズを変更する画像を添付します。
1. 次のいずれかの操作を行います。

   * 実稼動スペシャリストをタスクに割り当てます。 タスクへの共同作業者の割り当てについて詳しくは、[作業担当者の使用](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)を参照してください。
   * タスクの&#x200B;**更新**&#x200B;領域で、**@**&#x200B;と入力し、実稼動スペシャリストを選択してから、更新を送信します。

   実稼動スペシャリストは、実行に3 ～ 5分かかり、そのステータスを更新領域に投稿します。

1. （条件付き）実稼動スペシャリストがより多くの情報を必要とする場合、更新エリアに投稿されます。 リクエストされた情報を投稿に返信します。

   プロダクションスペシャリストは、「更新」領域の画像に対して予定されている変更を一覧表示します。

   次に、プロダクションスペシャリストは、タスクにリストされているサイズで、添付された画像のサイズ変更されたバージョンを作成します。
