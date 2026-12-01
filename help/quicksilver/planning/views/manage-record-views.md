---
title: レコードビューの管理
description: Adobe Workfront Planningを使用する場合、テーブル、タイムラインまたはカレンダービューにレコードを表示できます。 この記事では、ビューを作成し、既存のビューを編集する方法について説明します。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 1add3649a83f64ef1063cba437d9a7cfc3c4657d
workflow-type: tm+mt
source-wordcount: '1394'
ht-degree: 33%
---
# レコードビューの管理

<!--

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

-->

{{planning-important-intro}}

Adobe Workfront計画領域でレコードタイプを選択すると、そのタイプのすべてのレコードをさまざまな方法で表示できます。

レコードをさまざまな形式で表示できるため、最適な方法で情報を柔軟に検索し、把握できます。 構造化された概要、時系列のストーリー、日付ベースのレイアウト、シンプルなスクロール可能なリストなど、各ビューで一意の視点を提供できます。

レコードは、次のビューで表示できます。

* テーブル

  詳しくは、[テーブルビューの管理](/help/quicksilver/planning/views/manage-the-table-view.md)を参照してください。

* タイムライン

  詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

* カレンダー

  詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-calendar-view.md)を参照してください。

* リスト

  接続されたレコードページのレコードは、リストビューで表示できます。

  >[!IMPORTANT]
  >
  >レコードタイプページのレコードリストには、リストビューを適用できません。 レコードの接続されたレコードページのリストビューは、接続されたプロジェクトのリストにのみ適用できます。<!--this will change-->

  詳しくは、次の記事を参照してください。

  * [レコードへの接続されたレコードページの追加](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [リスト表示の管理](/help/quicksilver/planning/views/manage-the-list-view.md)

この記事では、レコードビューに関する次の情報について説明します。

* [ビューの作成と編集](#create-or-edit-record-views)
* [&#x200B; ビューでリアルタイム プレゼンス指標を有効にする](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Workfront Planning レコード ビューの管理の詳細については、次の記事も参照してください。

* [レコードビューの削除](/help/quicksilver/planning/views/delete-record-views.md)
* [レコードビューの複製](/help/quicksilver/planning/views/duplicate-record-views.md)
* [ビューの共有](/help/quicksilver/planning/access/share-views.md)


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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>ワークフローライト以上</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe計画ライセンス</p></td> 
   <td><p> ビューを作成および削除するためのPlanning Standard</p>
   <p>ビュー要素を更新するPlanning Contributor以上</p>
   <p><b>メモ</b><p>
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
   <td>   <p>ビューに対する権限を管理</p>  
   <p>ビューの権限を表示して、ビュー設定を一時的に変更したり、ビュー設定を複製したりできます</p> </td> 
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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## レコードビューを使用する際の考慮事項

* Workfront プランニングのビューは、レコードタイプに固有です。 同じビューを 2 つの異なるレコードタイプに適用することはできません。
* 作成したビューは、自分と、そのビューを共有しているユーザーにのみ表示されます。
* ビューを変更または削除すると、そのビューに対する権限を持つすべてのユーザーに対して、ビューが変更および削除されます。
* 各ユーザーは最大100個のビューを作成できます。 レコードタイプには100以上のビューを表示できますが、1人のユーザーが作成できるビューは100までです。
* 一部のビュー要素は、同じレコードの複数のビューに適用できますが、各レコードビューに固有です。

  * フィルター
  * 並べ替え（テーブルビュー用）
  * 行のカラー（テーブルビュー用）
  * フィールド（テーブルビュー用）
  * 分類（タイムラインビュー用）
  * グループ化（テーブルとタイムラインビューの場合）
  * バーの外観（タイムラインビューとカレンダービュー用）
  * 行の高さ（テーブルと月次カレンダービュー用）

  例えば、テーブルビューでフィルターを作成する場合、フィルターの結果は、選択したビュー（テーブルビュー）でのみ表示され、レコードタイプに関連付けられているすべてのビューには表示されません。

  >[!TIP]
  >
  >一部のビュー要素は、すべてのビューで使用できるわけではありません。

<!--    
<div class="preview">

* Record views are organized in the following sections, by default: 

    * **My views**: Views you created. 
    * **Shared views**: Views shared with you by others. 
    * **System views**: Views created by the system. System views are available only for list views. 

    You cannot rename of modify default view sections. 

* You can create custom sections for your views and move your views or the views shared with you to the custom sections. You cannot move system views to a custom view. 

</div>
-->

<!--above - check for casing, right now it shows capital "V" for these sections-->

## レコードビューの類似点と相違点

テーブルビュー、タイムラインビューおよびカレンダービューの類似点と相違点を次の表に示します。

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| 機能 | テーブルビュー | タイムラインビュー | カレンダービュー | リスト表示 |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| テーブル形式でのレコードの表示 | ✓ |              | | ✓ |
| すべてのフィールドを表またはリストの列として表示する | ✓ |              |    | ✓ |
| フィールド（または列）の表示／非表示を切り替える | ✓ |               |    | ✓ |
| 各レコードのフィールド値を編集 | ✓ |               |             | ✓ |
| ビューにレコードを新しい行として追加 | ✓ |               |        | ✓ |
| ビューにフィールドを新しい列として追加 | ✓ |               |         | ✓ |
| 外部リストから行をコピーしてテーブルに貼り付ける | ✓ |               |          | ✓ |
| タイムラインでレコードを表示 |            | ✓ |             |  |
| レコードのフィルタリング | ✓ | ✓ | ✓ | ✓ |
| カレンダーにレコードを表示 |           |              | ✓ |  |
| レコードをグループ化 | ✓ | ✓ |  |  |
| レコードの並べ替え | ✓ |              |  | ✓ |
| カラーコードのレコード | ✓ | ✓ | ✓ |  |
| カラーコードのグループ化 |           | ✓ |  |  |
| 特定のレコードを検索 | ✓ | ✓ |  | ✓ |
| 他のユーザーとビューを共有する | ✓ | ✓ | ✓ | ✓ |
| ビューからレコードのページを開く | ✓ | ✓ |    | ✓ |
| 年と四半期ごとのレコードの表示 |           | ✓ |    |  |
| レコードを月別に表示 |           | ✓ | ✓ |  |
| レコードを週別に表示 |           |               | ✓ |  |
| ビューからの情報の書き出し | ✓ |               |    |  |
| 全画面表示 | ✓ | ✓ | ✓ |  |
| ビューでのレコードの作成 | ✓ | ✓ | ✓ | ✓ |
| つながりごとにレコードを分解し |          | ✓ |    |  |

## ビューを作成または編集 {#create-or-edit-views}

この節の情報は、次のビュータイプに適用されます。

* テーブル
* タイムライン
* カレンダー

リスト ビューについて詳しくは、[&#x200B; リスト ビューの管理](/help/quicksilver/planning/views/manage-the-list-view.md)を参照してください。

{{step1-to-planning}}


1. ワークスペースのカードをクリックします。

   ワークスペースが開き、レコードタイプがカードとして表示されます。

1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。

   デフォルトでは、選択したタイプのすべてのレコードがテーブルビューに表示されます。

1. 現在のビュー名の横にあるドロップダウンアイコン ![&#x200B; ドロップダウンアイコン &#x200B;](assets/drop-down-icon.png)をクリックし、**+新しいビュー**&#x200B;をクリックします。

1. 次のタイプのビューから選択します。

   * テーブル
   * タイムライン
   * カレンダー

1. 表示タイプを選択し、**作成**&#x200B;をクリックします。 新しいビューがドロップダウンメニュー<!--<span class="preview">in the **My views** section</span>-->に追加されます。

   <!--<span class="preview">Shared views are listed under the **Shared views** section. </span>-->

   >[!TIP]
   >
   >レコードタイプを作成すると、テーブルビューもデフォルトで作成されます。
   >
   >タイムラインまたはカレンダービューを作成するには、ビューを作成するレコードタイプに少なくとも2つの日付フィールドが必要です。
   >
   >それ以外の場合は、「タイムライン」および「カレンダー」オプションは淡色表示になります。
   >  

   ![&#x200B; ビューボックスを作成](assets/create-view-box.png)

   <!--
    1. <span class="preview">(Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-menu.png) > **Move to section** > choose a section to move the view to another section</span>
        <span class="preview">Or</span>
        <span class="preview">Click **New section** to create a section.</span>
        <span class="preview">The **New section** box opens.</span>
    1. <span class="preview">(Conditional) In the **New section** box, add a name for the section, then click **Create**.</span>
        <span class="preview">![New section box for views](assets/new-section-box-with-create-button.png)</span>
        <span class="preview">The view you selected is placed under the new section. You can move views between sections any time.</span>
        <span class="preview">Sections you create are visible only to you. Other users can create their own sections.</span>
    1. <span class="preview">(Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-menu.png), then click **Rename** to rename a section.</span>
    -->
1. （オプション）既存のビューを編集するには、現在のビュー名の右側にあるドロップダウンメニューをクリックし、**検索** フィールドにビュー名を入力して、キーボードのEnter キーを押します。

   >[!TIP]
   >
   >次のキーボードの組み合わせを使用して、任意のWorkfront計画ページからグローバル検索ボックスを開き、ビューを検索できます。
   >
   >* Windowsの場合はCTRL+K
   >* Macの⌘+K
   >
   >![&#x200B; グローバル検索ボックス &#x200B;](assets/global-search-box.png)

1. （オプション）ビューのドロップダウンメニューから、ビューを環境設定の順にドラッグ&amp;ドロップします。

   ![レコードタイプリストからのビュータイプドロップダウン](assets/view-types-drop-down-from-record-type-list.png)

1. （条件付き）タイムラインビューまたはカレンダービューを作成する際は、「**次へ**」をクリックします。

   デフォルトでは、ビューに次のいずれかの名前が付けられます。

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   この数字は自動的に 1 ずつ増えて生成されます。

1. （条件付き）タイムラインビューまたはカレンダービューに表示されるレコードの場合は、「**開始日**」と「**終了日**」を選択します。

   >[!NOTE]
   >
   >    レコード日付フィールドから選択するか、接続されたレコードまたはオブジェクトタイプから検索日付フィールドを選択できます。
   >
   >レコードタイプを接続する際にルックアップフィールドを選択する場合は、日付フィールド（MAXまたはMIN）に集計を使用する必要があります。 アグリゲーターを追加するだけで、タイムラインビューとカレンダービューの開始日と終了日として接続の日付を使用できます。
   >
   >詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。

1. 「**作成**」をクリックします。

   ビューは新しいタブとして表示されます。 ビューは、作成時または共有時からの時間順で表示されます。
1. （オプション）最後のビューの横にある&#x200B;**詳細** メニュー![詳細キャリアダウンアイコン ビュー](assets/more-caret-down-icon-views.png)をクリックすると、選択したレコードタイプのすべてのビューが表示されます。

   最後のビュータブの後の&#x200B;**その他**&#x200B;メニューに、追加のビューが表示されます。 **その他**&#x200B;メニューの横の数字は、追加のビューの数を示します。
1. （オプション）作成後にビューの名前を変更するには、ビューのドロップダウンメニューをクリックし、**詳細** メニュー![詳細メニュー](assets/more-menu.png) > **名前変更**&#x200B;をクリックしてビュー名を更新します

   または

   ビュー名をダブルクリックし、新しい名前を入力していきます。<!--ensure there is not another saving step here?!-->

1. （オプション）「**フルスクリーン**」アイコン ![&#x200B; フルスクリーンアイコン &#x200B;](assets/open-full-screen-icon.png)をクリックしてフルスクリーンで任意のビューを開き、**フルスクリーンを終了** アイコン ![&#x200B; フルスクリーンアイコンを終了](assets/exit-full-screen-icon.png)またはキーボードのEscapeをクリックしてフルスクリーンを終了します。

1. （オプション）特定のタイプのビューを管理するには、次の記事を参照してください。

   * [テーブルビューの管理](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [カレンダービューの管理](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## ビューでリアルタイム プレゼンス インジケーターを有効にする

ビューのリアルタイムのプレゼンス指標に従って、他のユーザーが同時にレコードを編集しているかどうかを確認できます。

>[!NOTE]
>
>リストビューでは、リアルタイムのプレゼンス指標を表示することはできません。

すべてのレコードビューの右上隅に表示すると同時に、レコード情報を編集している他のユーザーのアバター（デフォルト）。

テーブルビューを表示すると、レコードを表示しているときに別のユーザーが編集しているフィールドを表示することもできます。

詳しくは、[テーブルビューの管理](/help/quicksilver/planning/views/manage-the-table-view.md)を参照してください。



<!--## Add a view as a favorite - this is not possible yet-->
