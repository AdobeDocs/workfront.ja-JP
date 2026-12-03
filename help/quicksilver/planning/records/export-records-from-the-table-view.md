---
title: テーブルビューからのレコードの書き出し
description: レコードとその情報をテーブルビューからCSVまたはExcel ファイルに書き出すことができます。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: d8ac4d94-28b5-41d6-acb8-259696897c8a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yBnMy0QSCXt-mLASJQBOU8bUiyTOqzc4-VnWcB0msLU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '470'
ht-degree: 7%
---
# テーブルビューからのレコードの書き出し

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

レコードとその情報をテーブルビューからExcelまたはAdobe Workfront PlanningのCSV ファイルに書き出すことができます。

## アクセス要件

+++ 展開して、この記事の機能のアクセス要件を表示します。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront パッケージ</p></td> 
   <td> 
<p>プランニングパッケージを含む任意のWorkfrontまたはワークフロー</p> 
または
<p>スタンドアロン製品として購入された場合の任意のプランニング・パッケージ</p>

</td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>ワークフローライト以上</p>
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>Adobe計画ライセンス</p></td> 
   <td><p>Planning Contributor以上</p>
<p><b>メモ</b></p>
<p>すべてのお客様がPlanning Contributor ライセンスを持っているわけではありません</p>

</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>アクセスレベル設定</p></td> 
   <td> <p>ワークフローとPlanning パッケージの両方を持っている場合は、ワークフローとPlanning ライセンスタイプの両方をアクセスレベルに追加する必要があります</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>オブジェクト権限</p></td> 
   <td> <p>ワークスペースおよびレコードタイプに対する表示以上の権限</p>   
   <p>ビューに対するアクセス許可を表示または上げる</p>

</td> 
  </tr> 
  </tbody> 
</table>

Workfrontのアクセス要件について詳しくは、[Workfront ドキュメント &#x200B;](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)のアクセス要件を参照してください。

+++   


<!--
Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Light or higher </p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>View or higher permissions to a view</p>  
   </td> 
  </tr> 
</tbody> 
</table>
-->


## テーブルビューからのレコードの書き出し

テーブルビューを書き出す際には、次の点を考慮してください。

* Excel ファイルに書き出されたデータは、Workfront Planningのテーブルビューに適用されたフィルター、グループ化、並べ替えが保持されます。 グループ化はCSV ファイルには表示されません。

* サムネールとカスタム行の色は、書き出したファイルではサポートされていません。

* Workfront インターフェイスで表示されたフィールドのみが書き出されます。 非表示のフィールドは書き出されません。

テーブルビューまたはレコードタイプから情報を書き出すには：

1. レコードタイプページに移動し、表示ドロップダウンメニューでテーブルビューをクリックします。
1. 次のいずれかの操作を行います。

   * テーブルビューの名前にカーソルを合わせ、ビュー名の右側にある&#x200B;**詳細** メニュー![詳細メニュー](assets/more-menu.png)をクリックし、**書き出し**&#x200B;をクリックします。

   ![&#x200B; ビューの詳細メニュー](assets/view-more-menu-with-duplicate-option.png)

   * 「**共有**」 > 「**現在のビューを書き出し**」をクリックします。 このオプションは、テーブルビューを表示する場合にのみ使用できます。

   ![&#x200B; レコードタイプとビュー共有オプションを含む共有ボタン &#x200B;](assets/share-button-with-record-type-and-view-sharing-options.png)

1. Selectは、次のいずれかの形式です。

   * **Excel**
   * **CSV**

   >[!IMPORTANT]
   >
   >画面に別のビューを表示する場合、テーブルビューから情報を書き出すことはできません。 詳細メニューの「書き出し」オプションにアクセスするには、書き出すテーブルビューを表示する必要があります。

   ファイルがコンピューターにダウンロードされます。

1. （オプション）コンピューターのダウンロードフォルダーに移動し、ダウンロードしたファイルを見つけます。

   書き出されたファイルの名前は、次の形式に従います。

   `Name of the view - name of the record type`

   例えば、Campaigns レコードタイプのテーブルビューは、`Table view - Campaigns`という名前のファイルを生成します。

   ファイルには次の情報が表示されます。

   * Excel ファイルで、列ヘッダーが黒で強調表示される
   * Workfront インターフェイスに表示されるすべてのフィールドが、同じ条件で並べ替えられ、フィルタリングされます
   * グループ化はExcel ファイルに保存されます

   書き出したファイルを他のユーザーと共有したり、任意のコミュニケーションに添付したりできるようになりました。

</div>
