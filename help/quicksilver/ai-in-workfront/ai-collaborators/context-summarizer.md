---
user-type: administrator
product-area: system-administration;setup
title: コンテキストサマライザー
description: 事前構築済みのAI コラボレーターであるContext Summarizerが、Workfront計画レコードを要約し、その要約を接続されたWorkfront オブジェクトの更新として投稿する方法を説明します。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 11%
---
# コンテキストサマライザー

<div class="preview">このページに記載されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

コンテキストサマライザーは、Workfront計画レコードを要約し、その要約を接続されたWorkfront オブジェクトに更新として投稿する事前構築済みのAI コラボレーターです。 プランニング レコードを集計するたびに、接続されたオブジェクトは、変更に関する更新を受け取ります。 これにより、Workfront PlanningとWorkfrontの間でコンテキストが失われないように、概要データが下流に流れるようにします。

事前構築済みのAI コラボレーターについて詳しくは、[事前構築済みのAI コラボレーターの設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] パッケージ</td> 
   <td><p>任意のワークフローパッケージと任意のプランニングパッケージ</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] ライセンス</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td><p>コンテキストサマライザーを有効にするには、[!UICONTROL システム管理者]またはグループ管理者でなければなりません。</p></td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

* コンテキストサマライザーを使用する前に、このコンテキストサマライザーを有効にする必要があります。

  手順については、[&#x200B; レコードの接続](/help/quicksilver/planning/records/connect-records.md)を参照してください
* コンテキストサマライザーがレコードの変更でそのオブジェクトを更新する前に、Workfront オブジェクトをWorkfront計画レコードに接続する必要があります。
* Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。
* コンテキストサマライザーで使用される操作を実行するには、十分なCX Enterprise Coworker クレジットが必要です。

## コンテキストサマライザーを有効にする

コンテキストサマライザーをオンにするには：

{{step-1-to-setup}}

1. 左側のナビゲーションで、**AI Collaborators**&#x200B;をクリックします。
1. 画面の右上隅にある「**新しい共同作業者**」をクリックします。
1. **コラボレーターを追加** ページの&#x200B;**使用する準備ができました**&#x200B;領域で、**コンテキストサマライザー**&#x200B;の切り替えをオンにします。

共同作業者の追加ページについて詳しくは、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

## コンテキストサマライザーの使用

{{step1-to-planning}}

1. レコードを接続するワークスペースをクリックします。

   ワークスペースが開き、レコードタイプがカードとして表示されます。
1. レコードタイプのカードをクリックして、レコードタイプのページを開きます。
1. 要約するレコードの横にあるチェックボックスをクリックします。
1. 画面下部の青いバーで「**更新を要約**」をクリックします。

最後のサマリー以降の変更内容を含むサマリーは、Workfront オブジェクトの更新領域に表示されます。
