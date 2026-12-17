---
user-type: administrator
product-area: system-administration;setup
title: バージョン比較機能
description: ビルド済みのAI共同作業者であるバージョン比較機能が、ドキュメントの最新バージョンを以前のバージョンと比較し、変更内容の概要にコメントを追加する方法について説明します。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 8%
---
# バージョン比較機能

<div class="preview">このページに記載されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

バージョン比較機能は、あらかじめ用意されたAI共同作業機能で、ドキュメントの2つのバージョンを比較し、プロジェクトチームが手作業で違いを見つけることなく、より迅速にコンテンツを移動できるようにします。 最新のドキュメントのバージョンと以前のバージョンを比較し、コメントと変更の概要を示します。

事前構築済みのAI コラボレーターについて詳しくは、[事前構築済みのAI コラボレーターの設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] パッケージ</td> 
   <td><p>Select、Prime、またはUltimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] ライセンス</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td><p>バージョン比較を設定するには、[!UICONTROL システム管理者]またはグループ管理者である必要があります。</p><p>バージョン比較を使用するために特定のアクセスレベルは必要ありません。</p></td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

* バージョン比較を使用するには、Workfront管理者がバージョン比較を有効にする必要があります。
* 組織は、新しいドキュメント エクスペリエンスを使用する必要があります。 詳しくは、[Adobe クラウドストレージの概要](/help/quicksilver/review-and-approve-work/esm-overview.md)を参照してください。
* Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。
* バージョン比較で使用される操作を実行するには、十分なCX Enterprise Coworker クレジットが必要です。

## バージョン比較の設定

**要件：** ドキュメントには複数のバージョンが必要です。

バージョン比較を有効にするには：

{{step-1-to-setup}}

1. 左側のナビゲーションで、**AI Collaborators**&#x200B;をクリックします。
1. 画面の右上隅にある「**新しい共同作業者**」をクリックします。
1. **共同作業者を追加** ページの&#x200B;**使用の準備完了**&#x200B;領域で、**バージョン比較**&#x200B;切り替えをオンにします。

共同作業者の追加ページについて詳しくは、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

## バージョン比較の使用

ドキュメントのバージョンを比較するには：

1. ドキュメントのリストから、バージョンを比較するドキュメントを選択します。
1. 画面下部の青いバーで、**バージョンを比較**&#x200B;をクリックします。

   >[!NOTE]
   >
   >バーの&#x200B;**詳細** アイコン （3つのドット）をクリックすると、**バージョンを比較** オプションが表示されます。

変更内容の簡単な要約が記載された&#x200B;**アップデート**&#x200B;領域のバージョン比較コメント。
