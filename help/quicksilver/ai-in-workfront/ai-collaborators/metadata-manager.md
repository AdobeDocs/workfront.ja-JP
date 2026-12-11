---
user-type: administrator
product-area: system-administration;setup
title: メタデータマネージャー
description: 事前構築済みのAI コラボレーターであるMetadata Managerが、画像の検索可能なメタデータを提案し、適用する前に質問する方法をご紹介します。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 7%
---
# メタデータマネージャー

<div class="preview">このページに記載されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

Metadata Managerは、マーケティング部門がプロセスの後半ではなく、進行中のドキュメントを検索、タグ付け、ラベル付けするのに役立つ、事前構築済みのAI コラボレーターです。 検索可能な画像メタデータを提案し、適用する前に確認します。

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
   <td><p>メタデータマネージャーを設定するには、[!UICONTROL システム管理者]またはグループ管理者である必要があります。</p><p>メタデータマネージャーを使用するために特定のアクセスレベルは必要ありません。</p></td> 
  </tr> 
  </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

* Metadata Managerを使用する前に、Workfront管理者がMetadata Managerを有効にする必要があります。
* 組織は、新しいドキュメント エクスペリエンスを使用する必要があります。 詳しくは、[Adobe クラウドストレージの概要](/help/quicksilver/review-and-approve-work/esm-overview.md)を参照してください。
* Adobe CX Coworkerを有効にする必要があります。 詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。
* Metadata Managerで使用される操作を実行するのに十分なCX Enterprise Coworker クレジットが必要です。

## メタデータマネージャーの設定

メタデータマネージャーを有効にするには：

{{step-1-to-setup}}

1. 左側のナビゲーションで、**AI Collaborators**&#x200B;をクリックします。
1. 画面の右上隅にある「**新しい共同作業者**」をクリックします。
1. **コラボレーターを追加** ページの&#x200B;**使用する準備ができました**&#x200B;領域で、**メタデータマネージャー**&#x200B;の切り替えをオンにします。

共同作業者の追加ページについて詳しくは、[&#x200B; プレビュー環境での共同作業者の設定](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)を参照してください。

## メタデータマネージャーの使用

メタデータ マネージャーは、ドキュメントをアップロードするときに使用できます。 ユーザーはツールバーからトリガーする必要があります。

メタデータを生成するには：

1. メタデータを生成するドキュメントを含むドキュメントのリストに移動します。
1. メタデータを生成する各ドキュメントをクリックして選択します。
1. 画面下部付近の青いバーで、**メタデータの生成**&#x200B;をクリックします。

   ドキュメントのメタデータが生成されます。 メタデータマネージャーは、カスタムフォームをドキュメントに添付し、追加されたメタデータを説明する更新をドキュメントに追加します。

   さらに、文書が属する親オブジェクトの「更新」領域にコメントが投稿されます。 このアップデートでは、影響を受けるドキュメントへのリンクがリストされ、メタデータ生成を実行したユーザーがタグ付けされます。

1. ドキュメントの更新に投稿されたメタデータを表示します。

1. メタデータを調整または調整するには、ドキュメントに投稿された更新に返信します。 メタデータマネージャーは、あなたの返信に基づいて対応します。

