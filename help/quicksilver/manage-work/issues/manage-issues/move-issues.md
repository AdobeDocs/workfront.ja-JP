---
product-area: projects
navigation-topic: manage-issues
title: 問題の移動
description: イシューをプロジェクトとタスクの間で移動できます。
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 71%
---
# イシューを移動

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

次のオブジェクト間でイシューを移動できます。

* プロジェクトから別のプロジェクトへ
* タスクから同じプロジェクト内の別のタスク、または別のプロジェクト内の別のタスクへ
* タスクからプロジェクト、または別のプロジェクトへ
* プロジェクトから同じプロジェクト内のタスク、または別のプロジェクト内のタスクへ

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>任意</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td> 
   <ul><li>コントリビューター以上</li>
   <li>プロジェクトの「イシュー」セクションでイシューを移動するライト以上</li></ul>
   または
   <ul>   <li><p>リクエスト以上</p></li>
   <li><p>プロジェクトの「イシュー」セクションにイシューを移動するには、レビュー以上のライセンスが必要です。</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>イシューへのアクセス権を編集</p> <p>プロジェクトとタスクへのアクセス権またはそれ以上の権限</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> <p>イシューに対する権限の管理</p> <p>イシューを追加機能を使用してイシューを移動する項目に対する参加権限。</td> 
  </tr> 
 </tbody> 
</table>

* 詳しくは、[Workfront ドキュメント &#x200B;](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)のアクセス要件を参照してください。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## イシューの移動に関する考慮事項

ドキュメントを含むイシューや、リクエストキューに関連付けられているイシューを移動する際は、次の点を考慮してください。

* システム管理者またはグループ管理者は、「ユーザーがタスクを移動できるようにする」および「設定エリアで時間を記録した問題」の環境設定に応じて、時間を記録した問題の移動を禁止できます。 詳しくは、[システム全体のタスクおよびイシューの環境設定の指定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)を参照してください。

* **イシューがリクエストキューに関連付けられている場合：**&#x200B;イシューを別のオブジェクトに移動し、そのイシューをリクエストキューに関連付けると、移動したイシューは最初のイシューの元になったキューに関連付けられなくなります。
* **イシューにドキュメントが添付されている場合：**&#x200B;イシューを別のオブジェクトに移動し、イシューにドキュメントが添付されている場合、そのドキュメント、バージョンおよびプルーフも新しいイシューに移動します。 ドキュメントに関連付けられている承認は移動されません。
* **イシューがドキュメントまたはフォルダーにリンクされている場合：** Google Drive などのサードパーティのサービスにリンクされたドキュメントまたはフォルダーを含むイシューを移動すると、そのイシューと共にドキュメントへのリンクが移動します。
* **異なるストレージタイプを持つプロジェクト間でイシューを移動する場合**：イシューを従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに移動できます。 問題をAdobe クラウドストレージプロジェクトから従来のWorkfront ストレージプロジェクトに移行することはできません。 Workfront インスタンスには、両方の種類のドキュメントストレージがない可能性があります。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクトポータビリティ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)を参照してください。

* **問題を従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに移行する場合**:

  * コメント、カスタムフィールド、割り当てが問題とともに移動します。
  * ドキュメント、ファイルフォルダー、プルーフ、承認のワークフローは、元のプロジェクトに残ります。
  * 作業の承認と解決オブジェクトリンクが削除されます。
  * コメントのドキュメントの添付ファイルは削除されます。

  名前がAdobe クラウドストレージの命名規則に従っていない場合、Workfrontは問題の名前を自動的に変更します。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクト命名ルール &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)を参照してください。

## リスト内のイシューを移動

イシューのリストまたはイシューレポートから 1 つまたは複数のイシューを移動できます。

1. 移動する 1 つまたは複数のイシューを含むプロジェクトに移動します。

   または

   イシューレポートに移動します。

1. プロジェクトに移動した場合は、左側のパネルで「**イシュー**」をクリックします。
1. 移動する 1 つまたは複数のイシューを選択し、イシューリストの上部にある&#x200B;**「その他」メニュー**&#x200B;をクリックし、「**指定の場所に移動**」をクリックします。

   ![&#x200B; コピーしてリンクに移動](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. 「[手順2から1つの問題を移動](#move-a-single-issue)」の節で説明しているように、問題の移動を続行します。

## 単一のイシューを移動 {#move-a-single-issue}

1 つのイシューを表示時に移動できます。

### 単一のイシューを移動

1. 移動するイシューに移動し、イシュー名の右側にある&#x200B;**詳細** メニュー![詳細メニュー](assets/more-icon.png)をクリックし、**移動先**&#x200B;をクリックします。

   ![問題レベルで移動](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   **イシューを移動**&#x200B;ボックスが表示されます。

   ![問題ボックスを移動](assets/move-issue-box-nwe-350x280.png)

1. 「**宛先プロジェクトを選択**」セクションで、イシューの移動先のプロジェクトの名前を指定します。 デフォルトでは、現在のプロジェクトの名前が表示されます。

   >[!TIP]
   >
   >リストには 100 個のプロジェクトのみが表示されます。

1. （条件付き）イシューをプロジェクトに移動するアクセス権がない場合は、「**アクセスをリクエスト**」をクリックします。
1. （条件付き）宛先プロジェクトのタスクの 1 つにイシューを追加するアクセス権がある場合は、アクセス権をリクエストせずに、引き続き選択した宛先プロジェクトにイシューを移動します。

   ![問題を移動してアクセスを要求](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >Workfront 管理者がこれらのプロジェクトにイシューを追加できない場合、選択したプロジェクトが承認待ち、完了または無効の場合にも、同様のメッセージが表示されます。 詳しくは、[システム全体のプロジェクト環境設定の指定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。

1. （オプション）「**オプション**」セクションで、以下の表に示すいずれかの項目の選択を解除して、移動したイシューから削除します。 デフォルトでは、すべてのオプションが選択されています。

   >[!IMPORTANT]
   >
   >オプションリストで項目の選択を解除すると、データが失われます。 既存のイシューの情報は削除され、復元できません。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">すべて選択</td> 
      <td>このオプションの選択を解除すると、イシューを新しい場所に移動する際に、イシューのすべての情報を削除します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">割り当て</td> 
      <td>イシューに割り当てられているユーザー、担当業務またはチームを削除します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">進捗状況</td> 
      <td>イシューの完了率（存在する場合）を削除します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>ドキュメント</p></td> 
      <td> <p>ドキュメントのバージョン、リンクされたドキュメント、フォルダーなど、「ドキュメント」タブ内のすべての項目を削除します。

   <b>メモ</b>

   イシューでドキュメントを移動しないように選択した場合、ドキュメントは削除され、30 日間ごみ箱に入れられます。 管理者はそれらのドキュメントを復元でき、移動したイシューで復元されます。

   イシューを移動した後に削除すると、復元されたドキュメントは、ドキュメントを復元した管理者のユーザーページのドキュメントエリアに配置されます。
   <br> </p>
   <p>従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに問題を移動する場合、このオプションは選択解除され、使用できなくなります。 ドキュメントは元のプロジェクトに残ります。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">権限</td> 
      <td>イシューの共有先エンティティを削除します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">更新</td> 
      <td>イシューの「更新」セクションからコメントを削除します。</td> 
     </tr> 
    </tbody> 
   </table>


1. （オプション）「**タスクを選択**」セクションで、イシューを移動するタスクを選択します。
1. 「**イシューを移動**」、またはリストで複数のイシューを選択した場合は「**複数のイシューを移動**」をクリックします。

   移動されたイシューが、指定したプロジェクトに追加されます。




