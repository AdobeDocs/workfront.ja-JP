---
title: レコードページレイアウトの管理
description: Adobe Workfront Planningでは、レコードのプレビューとページのレイアウトを編集できます。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: c044b4df-f61d-48e0-be9b-e9fa151b092b
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/sFguOXM4KmnumOPmMdueqTMyH-UNFq01TsJG6L53fAM'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1792'
ht-degree: 6%
---

# レコードページのレイアウトの管理


<!--
<span class="preview">The information highlighted on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Adobe Workfront Planningでは、レコードのプレビューとページのレイアウトを編集できます。

レコードプレビューは、レコードタイプのビューに表示されるレコードページの小さいビューです。

レコードのプレビューとページのレイアウトを変更すると、同じタイプのすべてのレコードのプレビューボックスと詳細ページに変更が反映されます。

この記事では、レコードプレビューボックスまたはレコードページのレイアウトと外観を変更する方法について説明します。 レコードの編集について詳しくは、[&#x200B; レコードの編集](/help/quicksilver/planning/records/edit-records.md)を参照してください。

レコードページの編集を開始する前に、レコードタイプとレコードを作成する必要があります。

詳しくは、次の記事を参照してください。

* [レコードタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)

* [レコードの作成](/help/quicksilver/planning/records/create-records.md)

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
<ul> 
<li><p>プランニングパッケージを含む任意のWorkfrontまたはワークフロー</p></li>
または
<li><p>スタンドアロン製品として購入された場合の任意のプランニング・パッケージ</p></li></ul>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>Workflow Standard</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計画ライセンス</p></td> 
   <td><p>計画標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>アクセスレベル設定</p></td> 
   <td> <p>ワークフローとPlanning パッケージの両方を持っている場合は、ワークフローとPlanning ライセンスタイプの両方をアクセスレベルに追加する必要があります</p>   
</td> 
  </tr> 
  <tr>
   <td role="rowheader"><p>オブジェクト権限</p></td>
   <td>
   <p>ワークスペースおよびレコードタイプに対する権限を設定し、レコードに対する権限を管理します </p>  
   <p>システム管理者は、作成しなかったワークスペースも含め、すべてのワークスペースに対する権限を持っています。</p> 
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
<p>Any</p>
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
   <td>
   <p>Standard</p>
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
   <td>
   <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p> 
  </td>
  </tr>
 </tbody>
</table>
-->

## レコードページの操作に関する考慮事項

* デフォルトでは、レコードの詳細ページには、レコードに関連付けられたすべてのフィールドが表示されます。

* プレビューページまたは詳細ページでは、レコードの新しいフィールドを追加できません。 プレビューページと詳細ページに表示するには、テーブルビューに新しいフィールドを追加する必要があります。

* レコードプレビューまたは詳細ページにセクションを追加して、共通の基準で情報を整理し、見つけやすくすることができます。

* 次の変更は、同じタイプのすべてのレコードに影響し、これらのレコードにアクセスするすべてのユーザーに表示されます。

  * フィールドの並べ替え
  * セクションの追加または削除
  * 接続されたレコードページの追加または削除

* レコードのプレビューで行った変更を表示すると、レコードの詳細ページにすぐに表示されます。 レコードページで行った変更は、レコードプレビューボックスにも表示されます。

* カバー画像またはサムネールをレコードに追加することは、レコードプレビューまたはページの全体的なレイアウトの一部ではありません。 各レコードに一意のカバー画像またはサムネールを追加できます。 詳しくは、[&#x200B; カバー画像をレコードに追加](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)および[&#x200B; サムネールをレコードに追加](/help/quicksilver/planning/records/add-thumbnails-to-records.md)を参照してください。

* レコードのページには、次のタイプのページを追加できます。

  * 接続されたレコードページ

    詳しくは、「[接続されたレコードの追加」の節を参照してください。](#add-a-connected-records-page-to-a-record)

## レコードプレビューまたはページへのセクションの追加

レコードページにセクションを追加する際には、次の点を考慮してください。

* セクションを追加できるのは、レコードのすべてのフィールドを表示するときだけです。 テーブルビューで非表示のフィールドを非表示にした場合、セクションを追加することはできません。
* ページに含めることができるセクションの数に制限はありません。
* 空のセクションを持つことはできません。 セクションには少なくとも1つのフィールドが必要です。
* フィールドをセクション間でドラッグ&amp;ドロップできます。 詳しくは、この記事のレコードプレビューまたは詳細ページ [&#128279;](#manage-fields-in-the-records-details-tab)の「 フィールドを管理する」の節を参照してください。
* セクションからすべてのフィールドを削除すると、セクションは自動的に削除され、復元できません。

レコードプレビューまたはページにセクションを追加するには：

{{step1-to-planning}}

1. ワークスペースのカードをクリックします。

   ワークスペースが開き、レコードタイプがカードとして表示されます。

1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。

1. 任意のタイプのビューで、レコードの名前をクリックします

   または

   テーブル表示で、最初の列の「**詳細を開く**」アイコン「![&#x200B; テーブル名フィールドで詳細を開く」アイコン「](assets/open-details-icon-in-table-name-field.png)」をクリックします。

   レコードのプレビューがビューで開きます。

   ![詳細ボックス &#x200B;](assets/details-box.png)

1. （オプション）レコードプレビューの右上隅にある「**新しいタブで開く**」アイコン「![新しいタブアイコンで詳細を開く](assets/open-details-in-a-new-tab-icon.png)」をクリックして、新しいタブでレコードのページを開きます。

   レコードページが開きます。 「詳細」タブがデフォルトで開きます。

   ![詳細ページ &#x200B;](assets/details-page.png)

1. レコードのプレビューまたはページの「**詳細**」タブで、フィールドの左側にある空白にカーソルを合わせ、**セクションを追加** アイコン ![&#x200B; セクションを追加アイコン &#x200B;](assets/add-section-icon.png)をクリックしてセクションを追加します。
1. セクションの名前の中をクリックし、**名称未設定のセクション**&#x200B;を名前に置き換え、「Enter」をクリックします。 セクションの下に表示されるフィールドは、自動的に新しいセクションの一部になります。
1. この記事の「[&#x200B; レコードのプレビューまたは詳細ページのフィールドを管理](#manage-fields-in-the-records-details-tab)」の説明に従って、フィールドを新しいセクションにドラッグ&amp;ドロップします。

1. （オプション）セクション名にカーソルを合わせて、**詳細** メニュー![詳細メニュー](assets/more-menu.png)をクリックします。

   ![&#x200B; レコードページのセクションのその他のメニューオプション &#x200B;](assets/more-menu-options-for-section-on-record-page.png)
1. （オプション）次のいずれかの操作を行って、セクションを編集します。

   * 「**名前変更**」をクリックして、セクションの名前を変更します

     >[!TIP]
     >
     > セクションの名前をインラインで変更するには、名前をクリックします。

   * **上に移動**&#x200B;をクリックして、セクションを1つ上に移動します

     または

     **下に移動**&#x200B;をクリックして、セクションを1つ下に移動します。
     セクション内のすべてのフィールドがセクションと共に移動します。

   * 「**削除**」をクリックして、セクションを削除します。 セクションは削除され、復元できません。 このタイプのレコードにアクセスするすべてのユーザーは、削除されたセクションを表示しなくなります。

1. セクション名の左側にある下向き矢印をクリックしてセクション名を折りたたむか、右向き矢印をクリックしてセクション名を展開します。
すべてのセクションはデフォルトで拡張されます。

1. （オプション）セクション名の左側にある&#x200B;**グラブ** アイコン ![&#x200B; グラブアイコン &#x200B;](assets/grab-icon.png)をクリックし、目的の場所にドラッグ&amp;ドロップします。

   セクションの新しい位置は、レコードを表示しているすべてのユーザーに対して、同じタイプのすべてのレコードのプレビューとページの両方で更新されます。

   セクションとフィールドの順序に対するすべての変更は自動的に保存されます。

1. （オプション）レコードの詳細ページ ![&#128279;](assets/export-icon-in-record-details-page.png)の&#x200B;**書き出し** メニュー書き出しアイコンをクリックして、「詳細」タブをWordまたはPDF ファイルに書き出します。 詳しくは、[&#x200B; レコードの詳細の書き出し](/help/quicksilver/planning/records/export-the-record-page.md)を参照してください。

   >[!TIP]
   >
   >フィールドが非表示になっているカスタム詳細ページでは、書き出しは使用できません。


1. （オプション）「**詳細**」タブの横にある「**接続**」タブをクリックします。 「**接続**」タブをクリックする前に、**詳細**&#x200B;をクリックする必要がある場合があります。

   選択したレコードに接続されているすべてのレコードまたはオブジェクトは、レコードタイプの名前または属するアプリケーションの下に表示されます。

   Workfront Planning![&#128279;](assets/connections-tab-on-record-in-workfront-planning.png)のレコードの「接続」タブ

1. （オプション）「Connections」タブの右上隅にある「**すべてのレコードを表示**」設定をSelectします。 接続されているレコードタイプがすべて表示されます。これには、まだ接続されているレコードがないレコードタイプも含まれます。 デフォルトでは、切り替えスイッチは選択解除され、接続されたレコードがないレコードタイプは非表示になります。

1. （オプション）「**接続**」をクリックして、接続されたレコードタイプにさらにレコードを追加します。 詳しくは、[レコードの接続](/help/quicksilver/planning/records/connect-records.md)を参照してください。

1. （オプション）レコードカードにカーソルを合わせ、レコードの切断アイコン **-**&#x200B;をクリックしてから、**切断**&#x200B;をクリックします。 <!--this is copied to the Manage the Planning page in Workfront article; update in both articles-->
次のことが発生します。
   * レコードはWorkfront オブジェクトに接続されなくなりました。
   * Workfront オブジェクトは、レコードの接続フィールドからWorkfront Planningからも削除されます。
   * プランニングレコードに接続されているWorkfront ルックアップフィールドの値も削除されます。

<!--
1. <span class="preview">(Optional and conditional) If your workspace manager created a record type hierarchy for your workspace and if you have records connected to the current record, click the **hierarchy** icon ![Record hierarchy map icon](assets/record-hierarchy-map-icon.png) to open the record hierarchy map. </span>
   <span class="preview">For more information, see the [Manage the record hierarchy map](#manage-the-record-hierarchy-map) section in this article. </span>
-->

## レコードの「詳細」タブのフィールドを管理する

{{step1-to-planning}}

1. ワークスペースのカードをクリックします。

   ワークスペースが開き、レコードタイプがカードとして表示されます。

1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。

1. 任意のタイプのビューで、レコードの名前をクリックします

   または

   テーブル テーブル表示から、最初の列のテーブル名フィールド ![&#128279;](assets/open-details-icon-in-table-name-field.png)で&#x200B;**詳細を開く** アイコン 詳細を開くアイコンをクリックします。

   レコードのプレビューがビューで開きます。

   ![詳細ボックス &#x200B;](assets/details-box.png)

   <!--
   1. (Optional and conditional) If you are using the Production environment, depending on which fields you want to display in the Details page, do one of the following:
      * Select the **Show all fields** setting to include all the record's fields in the **Details** page. This is the default setting. 
      * Deselect the **Show all fields** setting to exclude the record's fields that are hidden in the table view of the record from the **Details** page.
         >[!TIP]
         >
         >* The **Show all fields** setting is available only in the record's Details preview box. It is not available when the record's Details page opens in a browser window.
         >* You cannot add sections to a record's page when you exclude hidden fields in the Details preview box. 
   1. (Optional and conditional) If you are using the Preview environment, the details area opens by default in the **Selected table view fields** view. This displays only the fields that are visible in the table view. 
      >[!TIP]
      >
      >The **Selected table view fields** view is only available when you view records in the table view in the record's details preview page. 
      >The **Selected table view fields** is not available for any other record type view or for the record's details page that opens in a browser window. 
   -->



1. すべてのフィールドを表示するには、ページビューのドロップダウンメニューを展開し、**すべてのフィールド**&#x200B;を選択します。
1. （オプション）「**新しい詳細**」をクリックして新しい詳細ページを追加し、カスタマイズしてから、次の操作を行います。

   1. **ビューを作成** ボックスで、新しい詳細ページビューの名前を追加し、**作成**&#x200B;をクリックします。
   1. ビューのフィールドにカーソルを合わせ、フィールドの左側にある&#x200B;**フィールドを非表示** アイコン ![&#x200B; フィールドを非表示アイコン &#x200B;](assets/hide-field-in-details-page-icon.png)をクリックして、フィールドを非表示にします。

      >[!TIP]
      >
      >* カスタムページは、レコードにアクセスするすべてのユーザーが表示できます。
      >* 選択した最後のページビューは、同じタイプの別のレコードを開いたときにデフォルトで開くページビューです。

   1. （オプション）詳細ページの上部にある&#x200B;**フィールドアイコン** ![&#x200B; フィールドアイコン &#x200B;](assets/fields-icon.png)をクリックし、詳細ページでフィールドを非表示または表示します。

      >[!TIP]
      >
      >**フィールド** アイコンは、**選択済みテーブルビュー**&#x200B;または&#x200B;**すべてのフィールド** ビューに詳細ページを表示する際には使用できません。

   1. （オプション）カスタム詳細ページビューの名前を編集するには、ビューの名前にカーソルを合わせて&#x200B;**詳細** アイコン ![詳細アイコン &#x200B;](assets/more-menu.png)をクリックし、**編集**&#x200B;をクリックします。
   1. （オプション）カスタム詳細ページビューを削除するには、ビューの名前にカーソルを合わせて&#x200B;**詳細** アイコン ![詳細アイコン &#x200B;](assets/more-menu.png)をクリックし、**削除**&#x200B;をクリックしてから&#x200B;**削除**&#x200B;をクリックして確認します。 削除された詳細ページビューは復元できません。

1. （オプション）接続されたレコードに移動する場合は、詳細ページの上部にあるパンくずリストでそのレコードの名前をクリックします。

   パンくずリストにレコード名が表示されない場合は、**詳細**&#x200B;をクリックします。 これにより、複数の行にパンくずリストが表示されます。 「**Less**」をクリックしてパンくずリストを短くし、1行に表示します。

   >[!TIP]
   >
   >レコードの詳細ページでパンくずリストを表示するには、ワークスペースに接続されたレコードタイプ、レコード、階層が必要です。

1. （オプション）レコードプレビューの右上隅にある&#x200B;**新しいタブで開く** アイコン ![新しいタブアイコンで詳細ボックスを開く](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->をクリックして、新しいタブでレコードのページを開きます。

   レコード **詳細** ページが新しいタブで開きます。

   ![詳細ページ &#x200B;](assets/details-page.png)

1. レコード **詳細** タブで、フィールド名の左側にある&#x200B;**グラブ** アイコン ![&#x200B; グラブアイコン &#x200B;](assets/grab-icon.png)をクリックし、目的の場所にドラッグ&amp;ドロップします。

   >[!TIP]
   >
   >フィールドを別のセクションにドラッグ&amp;ドロップできます。
   >セクションには少なくとも1つのフィールドが必要です。
   >

   フィールドの新しい位置は、レコードを表示しているすべてのユーザーについて、同じタイプのすべてのレコードのプレビューとページの両方で更新されます。

   レコードのプレビューまたはページのレイアウトに対するすべての変更は、自動的に保存されます。

## レコードへの接続されたレコードページの追加

接続されたレコード ページのタブをレコードの詳細領域に追加することで、接続されたレコードまたはオブジェクトからの情報を表示できます。 これにより、テーブルまたはリスト表示の接続されたレコードがタブに追加されます。

詳細については、[接続されたレコードの追加ページをレコードに追加する](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)を参照してください。


<!--

<div class="preview">

## Manage the record hierarchy map 

Your workspace manager might create record type hierarchies for your workspaces. 

For information, see [Create workspace hierarchies ](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md).

You can see the same hierarchies between the actual records of those types when they are connected. 

Consider the following when working with connected records: 

* You can view the record hierarchy in the breadcrumb of a record at the top of a record Details page. 
* You can view connected records in the Connections page of a record. 
* You can view more information about the connected records, remove them or access their Details page when you display the record hierarchy map on the Connections page. 

To view connected records in the record hierarchy map: 

1. Open a record in the workspace.
1. Go to the **Connections** page.
1. Switch between the display options at the top of the page:
   * **Cards:** Shows connected records as cards.
   * **Map:** Shows connected records as a hierarchy map, with the record you opened in the context of the hierarchy.

1. In the hierarchy man, review the connected records. The top-level record displays in the left of the map. All other records connect to the top-level record or to other records, and the dependencies are connected. 
1. (Optional) Click the **+** icon on a record card to expand the record and see its full details.
1. (Optional) Select a record to open its Details preview page.
1. To change the display of the hierarchy map, do one of the following: 

   * Click **View** to configure fields that you want to display on each card. You can select from all the visible records' fields. The name of the record and the record type display by default. 
   * Click **Expand all**, then **Expand all records** to confirm, to view all connected records in the hierarchy.
   * Click **Collapse all** to view the top-level record and its immediate connections. This is the default view. 
   * Click the **Full screen** icon ![Full screen icon](assets/full-screen-icon.png) to open the hierarchy map in full screen. 
   * Click the **Rotate icon** ![Rotate icon](assets/rotate-icon.png) to rotate the hierarchy and display the top-level record at the top of the hierarchy. All other connections display underneath it. 
   * Click the **Fit to screen icon** ![Fit to screen icon](assets/fit-to-screen-icon.png) to fit the hierarchy map to the screen, or click the magnifying glass to minimize or maximize the display of the hierarchy map. 

1. (Optional) Click **Export**.

      >[!TIP]
      >
      >Before you export, expand the cards that you want to show in full detail. Details that appear only on hover are not included in the export.

1. (Optional) Save or share the exported file.

</div>
-->

<!--

I am not seeing these - should they be added to the top??

## Preview connections from the Details page

Use the hover preview to check connections without leaving the record you're working on.

1. Open a record in the workspace.
2. On the **Details** page, find a connection field.
3. Hover over a connected record to see a preview of its connections.
4. (Optional) Select the connected record to open it.

If a connection field is controlled by a dependent connection, the preview shows which values are currently limiting the available choices.

## Related information

* Connection fields
* Set up workspace permissions
* Connections page

-->


<!--
this content has been moved to the page linked above
Consider the following when adding a Connected records page to a record: 

* You can add a Connected records page to a record after you connected record or object types to the record type from the table view of a record type.

* You can add a Connected records page from a record's preview area or the record's page.

* Connected records pages display only the connected objects or records from one object or record type in a table view. The page does not display all records of that type. 

* You can add Connected records pages for the following connected record or object types:

   * Workfront Planning record types
   * Workfront projects, programs, portfolios, groups, or companies. You can view the connected Workfront objects even when you do not have permissions to access them in Workfront. 

To add a Connected records page:

1. Click the name of the record to open it from any view of a record type page. 
1. Click **Add page** from one of the following areas: 

   * The record's preview window
   * The record's details page, after clicking the **Open in new tab** icon ![Open details in a new tab icon](assets/open-details-in-a-new-tab-icon.png) in the upper-right corner of the preview page.  

   The **Create page** box opens.

   ![Add Connected records page modal](assets/add-connection-view-page-modal.png) 

1. Add the **Page name**, click **Connected records page**, then click **Create**.

   A new connected records page is added as a new tab to the record's page.
   
   The records that are connected to the current record display in the table view.  

      >[!TIP]
      >
      >You must add connected records in the table or Details area of a record before you can display them in a connected records page.

   (^^^^^^All fields of the connected record display in the table view of the connected record's tab.^^^^^^^^)
   
   The first five fields of the connected records display by default. (^^^^No lookup fields display by default.^^^^^^^)

   ![Audience connected table view under campaign details](assets/audience-connected-table-view-under-campaign-details-page.png)

1. (Optional) Search for or click the name of a connected record or object type in the list.

1. (Optional and conditional) In the table view of the connected records page, do any of the following when viewing connected Planning records or any Workfront objects except for projects: 

   * Click the name of a record. This opens the record's page in a new tab. 

   * Click **Connect** at the bottom of the table view to connect more records, then click outside the connection box to close it. The new records are automatically added to the table. 

      For information, see [Connect records](/help/quicksilver/planning/records/connect-records.md).
   * Edit any information from the connected records inline in the table view. 

   * Hover over a connected record's name, then click the **More** menu ![More menu](assets/more-menu.png)
   
      Or 
      
      Select one of the records, then click one of the following options in the blue bar at the bottom of the list: 

      * **View** to open the record page in a new tab
      * **Copy link** to copy a link to the record page
      * **Edit thumbnail** to open the **Record thumbnail** box and edit the record's thumbnail image
      * **Duplicate** to duplicate the connected record. The duplicated record is also connected to the current record.
      * **Insert record above or below** to add new records to the connected record type. New records added here are also connected to the current record. This option is not available in the blue bar when selecting a record in the table.
      * **Delete** to delete the record. Deleting a connected record deletes it from its record type and from everywhere where the record is connected.

      For information about editing records in the table view, see [Edit records](/help/quicksilver/planning/records/edit-records.md). 

      >[!TIP]
      >
      >You can select more than one record or object to delete them.

   * Inline edit any of the Planning records in the table on the Connected records page. 
   
      All other Workfront objects display in a read-only table view and you cannot edit them. 
   
1. (Optional and conditional) In the table view of the connected records page, do any of the following when viewing connected Workfront projects:

     * Click **Connect records** in the upper-right corner of the connected record page to connect existing projects.

      For information, see [Connect records](/help/quicksilver/planning/records/connect-records.md).
     * Inline edit project information in the table.
     * Click **New row** to create a project without a template. The new project is connected to the current record immediately.

         For more information, see [Create Workfront objects from Workfront Planning as you connect them to records](/help/quicksilver/planning/records/create-workfront-objects-from-workfront-planning.md)
     * Hover over a project and click the **More** menu [More menu](assets/more-menu.png)
     
         Or

         Select one or more projects, and notice the blue bar at the bottom of the list, then click one of the following:
         
         * **Delete** to delete the project. Deleting a project disconnects it from the record and moves it to the Workfront's Recycle Bin. 
         * **Disconnect** to disconnect the project from the record. Disconnecting a project removes it and all the values of its lookup fields from the current record.
      
1. (Optional) Double-click the name of the **Connected records page** tab

   Or

   Hover over the name of the tab, then click **More** ![More menu](assets/more-menu.png), then click **Rename** to rename to new Connected view tab.
1. (Optional) Use any of the following view elements in the toolbar of a connected record page to manage the table view:

   * Filters
   * Sort
   * Grouping
   * Fields, to display, hide, or rearrange fields
   * Row height
   * Search

   For information, see [Manage the table view](/help/quicksilver/planning/views/manage-the-table-view.md). 

   >[!NOTE]
   >
   >You cannot create, edit, or delete fields in the table view of a connected record's tab.
   
1. (Optional)  Hover over the name of the Connected records page tab, click **More** ![More menu](assets/more-menu.png), then click **Delete** to remove to tab.
-->


<!--
## Add a Brief page to a record

(^^^^^^^^^^move this content to its own article, like you did above - leave the header here with a link^^^^^^^^^^^^)

You can add a Brief page to the record's preview or pages. 

Brief pages contain the same information as the Details tab, in a read-only format. edit this when we can remove fields from this page
-->

<!--
1. From a record's page view, click the name of a record to open its preview or page.
1. Click **Add page** > **Brief**. 
1. Add the **Page name**, then click **Create**. 
-->
