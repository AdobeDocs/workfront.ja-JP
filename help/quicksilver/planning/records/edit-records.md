---
title: レコードの編集
description: レコードの情報は、Adobe Workfront プランニングで編集できます。 レコードの作成と編集を開始する前に、レコードタイプを作成する必要があります。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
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
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '3191'
ht-degree: 25%
---
# レコードの編集

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

レコードに関連付けられたフィールドの値を編集することで、Adobe Workfront プランニング内のレコード情報を編集できます。

レコードの作成と編集を開始する前に、レコードタイプを作成する必要があります。

詳しくは、[リクエストタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)を参照してください。

レコードの作成について詳しくは、[レコードの作成](/help/quicksilver/planning/records/create-records.md)を参照してください。

&lt;! – 詳細ビューのフィールドがテーブルビューのフィールドと同じであることに注意してください。この記事は、この情報を参照するために、「レコード表示を管理」ビューからリンクされています – >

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
   <td role="rowheader"><p>Adobe Workfront ライセンス設定</p></td> 
   <td><p><span class="preview">通貨タイプのフィールドを編集するには、財務データへの編集アクセス権が必要です</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>オブジェクト権限</p></td> 
   <td>   <p>ワークスペースに対するアクセス許可、レコードタイプ、およびレコードに対するアクセス許可の管理に貢献する権限</p>  
   <p>システム管理者は、作成しなかったワークスペースも含め、すべてのワークスペースに対する権限を持っています。</p> </td> 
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
   <td> <p>Standard</p> 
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
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## レコードの編集に関する考慮事項

* ワークスペースへの権限がある場合は、自分が作成したレコードや他のユーザーが作成したレコードを編集できます。
* 次のエリアからレコードフィールドを編集できます。

  * レコードビューでのレコードのプレビュー
  * レコードの詳細ページ
  * テーブルビューでのインライン。
  * レコードのサイズ変更またはドラッグ&amp;ドロップ時のカレンダーとタイムラインビュー。 これにより、レコードの日付が更新されます。

* ユーザーがビュー内のレコードを編集すると、変更内容はすべてのビューですぐに表示され、レコードページは他のすべてのユーザーに表示されます。

* 次のタイプのフィールドは自動的に更新され、手動で値を編集することはできません。
  * 他のレコードからリンクされたフィールド
  * 数式タイプのフィールド
  * システムフィールド（作成者、作成日、最終変更者、最終変更日、承認日、承認者、レコード ID）
* 表示するレコードが他のレコードにリンクされている場合、編集するレコードの新しい情報は、そのレコードがリンクされているすべてのワークスペースのリンクされたレコードに反映されます。
* レコードを一括で編集することはできません。<!--this will probably change-->
* URLは、http://、https://、ftp://、または次で始まる場合にのみ、1行テキストフィールドタイプのリンクとして認識されます。 <www>. .
* 各レコードにカバー画像を追加できます。 画像は各レコードに対して一意であり、同時にすべてのレコードには適用されません。 詳しくは、[&#x200B; レコードへのカバー画像の追加](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)を参照してください。
* レコードの詳細ページのフィールドの順序を編集できます。 詳しくは、[&#x200B; レコードページレイアウトの管理](/help/quicksilver/planning/records/manage-the-record-page.md)を参照してください。
* タイムラインビューとカレンダービューでレコードのサイズを変更したり、位置を変更したりすることで、レコードの開始日と終了日を編集できます。

  レコードに選択した開始日と終了日が読み取り専用の場合、レコードのサイズ変更や再配置はできません。 例えば、レコードの開始日と終了日にルックアップフィールドまたは数式フィールドを使用する場合、タイムラインビューとカレンダービューでレコードのサイズを変更したり、レコードの位置を変更したりすることはできません。<!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  レコードの日付を編集するには、この記事の次のいずれかの節を参照してください。

  * [レコードタイプのカレンダービューでレコードを編集する](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [レコードタイプのタイムラインビューでのレコードの編集](#edit-a-record-in-the-timeline-view-of-a-record-type)

<!--
<div class="preview">

* Single-line text and number fields can be set to have unique values. Any duplicate values are highlighted with a warning. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md). 

</div>
-->

## レコードの編集

次のエリアからレコードを編集できます。

* [テーブルビュー](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [タイムラインビュー](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [カレンダービュー](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [ビューでのレコードのプレビュー](#edit-a-record-from-the-records-preview-in-a-view)
* [レコードのページ](#edit-a-record-from-the-records-page)
* [「計画」セクションのWorkfront オブジェクト](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### レコードタイプのテーブルビューでレコードをインラインで編集

テーブルビューからレコードを編集すると、レコードを表示しているときに、他のユーザーが編集しているフィールドが表示されます。

詳しくは、[レコードビューの管理](/help/quicksilver/planning/views/manage-record-views.md)を参照してください。

グループ化またはサブグループ化の最後のレコードの後に新しいレコードを追加すると、Workfrontは、新しいレコードのグループ化に含まれるフィールドを自動的に更新します。 必要に応じて、これらのフィールドを手動で編集できます。レコードはグループ化から削除される場合があります。

詳しくは、[レコードの作成](/help/quicksilver/planning/records/create-records.md)を参照してください。

{{step1-to-planning}}

1. レコードを編集するワークスペースをクリックします

   ワークスペースが開き、レコードタイプがカードとして表示されます。
1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。
1. （条件付き）テーブルビューのタブをクリックするか、「**+ 表示**」をクリックして、テーブルビューを作成します。 最後にアクセスしたときに別のタイプのビューでレコードタイプを表示した場合を除き、テーブルビューがデフォルトのビューになります。

   選択したレコードタイプに関連付けられているレコードが、テーブルビューに表示されます。

1. （オプション）検索ボックスをクリックし、キーワードを追加して、編集するレコードを見つけます。

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. レコードの行内をクリックして、レコードに関する情報の編集をインラインで開始します。

   ![書式設定テーブル表示を含むレコード段落フィールドを編集](assets/edit-record-paragraph-field-with-formatting-table-view.png)

   >[!TIP]
   >
   >  次のフィールドは読み取り専用で、Workfront によって自動的に更新されるので、情報を編集できません。
   >  
   >  * レコードタイプと追加されたルックアップフィールドを接続して作成される接続参照フィールド。 詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。
   >  * 次のタイプのフィールド：作成者、作成日、最終変更者、最終変更日、数式フィールド。

1. （オプションおよび条件付き）段落タイプのフィールドを編集する場合、次の&#x200B;**リッチテキスト**&#x200B;書式オプションを使用します：

   * 太字
   * 斜体
   * 下線
   * リンクを追加
   * 箇条書きリストを追加
   * 番号付きリストを追加

   <!--update screen shot at release of new rich test box and move it below the next step-->

   ![段落フィールドのリッチテキストツールバー](assets/rich-text-toolbar-on-paragraph-field.png)

   <!--
    1. <span class="preview">(Optional) Click the **Expand** icon ![Expand icon](assets/expand-icon.png) in the upper-right corner of the rich-text editing box to enlarge it, add your changes, then click **Save**.</span>
    -->

1. （オプション）接続されたレコードフィールドをダブルクリックして、接続済みレコードやオブジェクトを別のレコードに追加します。 詳しくは、[レコーのを接続](/help/quicksilver/planning/records/connect-records.md)を参照してください。
1. キーボードの **Enter** キーを押すか、行の外側をクリックして変更を保存します。 変更点は自動的に保存されます。 テーブルビューの右上隅に&#x200B;**保存済み**&#x200B;インジケータが短時間表示され、変更が保存されたことを示します。

1. （オプション）あるフィールドから別のフィールドに情報をコピー＆ペーストするには、次のいずれかの操作を行います。

   * 1つのフィールドの1つまたは複数の既存の値をコピーしてから、別のレコードの同じタイプのフィールドにペーストします
   * 列の列ヘッダーをクリックして選択、コピーし、別の列の列見出しをクリックして、コピーした列の内容をペーストします。 列には、類似したフィールドタイプが含まれている必要があります。
   * Shift キーを押したまま、表内の複数の行をクリックして選択し、選択した行の情報をコピーしてから、別の行をクリックして、選択した情報を新しい行とその後の行にペーストします。 これはプレビュー環境では不可能です。
   * 1つのセルから情報をコピーし、複数のセルを選択して、同じ情報を複数のセルに貼り付けます。 複数のセルを選択し、隣接する行や列から同じ情報を複数のセルに貼り付けることができます。
   * コピーするデータを含む既存のセルの右下隅にSelectを置き、同じデータを貼り付ける隣接するセルにドラッグ&amp;ドロップします。 すべてのセルに同じタイプの情報が含まれている必要があります。

     ![&#x200B; テーブルビューでのコピーペースト用に右下のコーナーをドラッグ可能](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * 外部ソース（Excel ファイルなど）から1つまたは複数のセルをコピーし、次のいずれかのフィールドタイプに貼り付けます。

     * ピープルフィールド： 1つの値を持つフィールドのみがサポートされます。
     * テキストフィールド：
     * フィールドを選択します。
     * 数値、パーセント、通貨フィールド。

   外部ソースから情報をコピーして、Workfrontや他のアプリケーションの接続フィールドなど、他のフィールドタイプに貼り付けることはできません。

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >次の点に注意してください。
   >
   >* 次のキーボードショートカットを使用して、情報をコピー＆ペーストします。
   >   * コピー：CTRL + C （⌘ + C for Mac）
   >   * 貼り付け：CTRL + V （⌘ + V for Mac）
   >
   >* レコードの詳細ページでは、フィールド値をコピーして貼り付けることはできません。 この機能は、レコードタイプのテーブルビューでのみサポートされます。
   >* 次のフィールドタイプのフィールド値をコピーして貼り付けることはできません。
   >
   >    * レコードタイプの接続時に作成されるルックアップフィールド。 リンクされたレコードフィールドをコピー＆ペーストできます。 詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。
   >    * 次のタイプのフィールド：作成者、作成日、最終変更者、最終変更日
   >* 接続フィールドをコピーして貼り付ける場合、またはフィールド値を選択する場合、コピーする値は最初にWorkfront Planningに存在する必要があります。

1. （オプション）次のキーボードショートカットを使用すると、レコードの情報の編集またはコピー＆ペーストの取り消しまたはやり直しを実行できます。

   * CTRL + Z （⌘ + Z for Mac）で変更を元に戻す
   * CTRL + Shift + Z （⌘ + Shift + Z for Mac）を使用して変更をやり直す

   >[!TIP]
   >
   >キーボードショートカットを複数回連続して使用して、複数の変更を元に戻すことができます。

1. （オプション）レコード名の右側にある&#x200B;**詳細** メニュー![詳細メニュー](assets/more-menu.png)をクリックし、次のオプションから選択します。

   * **表示**&#x200B;または&#x200B;**新しいタブで開く**：これにより、レコードページが開きます。
   * **リンクをコピー**: レコードのページにリンクをコピーします。
   * **サムネールを編集**: レコードにサムネールを追加するには、次の手順を実行します。
     詳しくは、[レコードへのサムネールの追加](/help/quicksilver/planning/records/add-thumbnails-to-records.md)を参照してください。
   * **重複**：これにより、レコードの同一の複製が作成されます。
   * **上にレコードを挿入/下にレコードを挿入**：新しい行を追加して、新しいレコードを追加できます。 これはプレビュー環境では不可能です。
   * **削除**: レコードを削除します。 削除されたレコードは、「最近削除されたレコード」ボックスに最大30日間保存されます。


### レコードタイプのタイムラインビューでのレコードの編集

<!--add another step about drag and drop here when that is available-->

1. タイムラインビューでレコードタイプページを開きます。 詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

1. レコードのバーの端にマウスポインターを置き、クリックし、その余白を別の日付にドラッグ&amp;ドロップします。 これにより、レコードの開始日または終了日が自動的に更新されます。

   ![&#x200B; タイムラインビューの左側のバーをサイズ変更](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. レコードバーをクリックして押したまま、別の位置にドラッグ&amp;ドロップして、タイムラインと日付を更新します。 レコードの開始日と終了日が自動的に更新されます。

   >[!IMPORTANT]
   >
   >レコードに選択した開始日と終了日が読み取り専用である場合、レコード バーの終了日をドラッグ&amp;ドロップしたり、レコードを別の日付にドラッグ&amp;ドロップしたりすることはできません。 例えば、レコードの開始日と終了日にルックアップフィールドまたは数式フィールドを使用する場合、タイムラインビューでレコードのサイズ変更や再配置を行うことはできません。<!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. レコードのバーをクリックして、そのレコードの詳細領域を開き、すべてのフィールドを編集します。

   詳しくは、この記事の「[&#x200B; ビューでのレコードのプレビューからのレコードの編集](#edit-a-record-from-the-records-preview-in-a-view)」セクションを参照してください。

### レコードタイプのカレンダービューでレコードを編集する

1. カレンダービューでレコードタイプページを開きます。 詳しくは、[&#x200B; カレンダービューの管理](/help/quicksilver/planning/views/manage-the-calendar-view.md)を参照してください。
1. （条件付き）カレンダービューでレコードのバーの端にカーソルを合わせ、その余白をクリックして別の日付にドラッグ&amp;ドロップします。 これにより、レコードの開始日または終了日が自動的に更新されます。

   サイズを変更するカレンダービューの![左端バー](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. レコードバーをクリックして押したまま、別の位置にドラッグ&amp;ドロップして、タイムラインと日付を更新します。 レコードの開始日と終了日が自動的に更新されます。

   >[!IMPORTANT]
   >
   >レコードに選択した開始日と終了日が読み取り専用である場合、レコード バーの終了日をドラッグ&amp;ドロップしたり、レコードを別の日付にドラッグ&amp;ドロップしたりすることはできません。 例えば、レコードの開始日と終了日にルックアップフィールドまたは数式フィールドを使用する場合、カレンダービューでレコードのサイズ変更や再配置を行うことはできません。<!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. レコードのバーをクリックして、そのレコードの詳細領域を開き、すべてのフィールドを編集します。

   詳しくは、この記事の「[&#x200B; ビューでのレコードのプレビューからのレコードの編集](#edit-a-record-from-the-records-preview-in-a-view)」セクションを参照してください。

### ビュー内のレコードのプレビューからレコードを編集する

{{step1-to-planning}}

1. レコードを編集するワークスペースをクリックします

   ワークスペースが開き、レコードタイプがカードとして表示されます。

1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。

1. 任意のタイプのビューから、レコードをクリックします

   または

   テーブル表示で、最初の列の「**詳細を開く**」アイコン「![&#x200B; テーブル名フィールドで詳細を開く」アイコン「](assets/open-details-icon-in-table-name-field.png)」をクリックします。 レコードのプレビューがビューで開きます。

   ![詳細ボックス &#x200B;](assets/details-box.png)

1. （オプション）レコードのタイトルの右側にある&#x200B;**詳細** メニューをクリックし、**名前を変更**&#x200B;をクリックします。 これにより、レコードのタイトルとして表示されるフィールドが更新されます。

   レコードのタイトルは、テーブルビューで表示されるときのレコードのプライマリフィールドです。 詳しくは、[プライマリフィールドの概要](/help/quicksilver/planning/fields/primary-field-overview.md)を参照してください。

1. レコードのプレビューでフィールド情報の編集を開始します。

   >[!TIP]
   >
   >  次のフィールドは読み取り専用で、Workfront によって自動的に更新されるので、情報を編集できません。
   >  
   >  * レコードタイプを接続して作成された他のレコードのルックアップフィールド。 詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。
   >  * 次のタイプのフィールド：作成者、作成日、最終変更者、最終変更日、数式フィールド。

1. （オプション）レコード名の左側にあるカラーサークルをクリックして、レコードカラーを変更します。
レコードは、作成時に自動的にカラーが割り当てられます。 **スウォッチ**&#x200B;または&#x200B;**カスタム**&#x200B;をクリックして、新しいカラーを選択します。

1. （オプション）「**カバーを追加**」をクリックして、カバー画像をレコードに追加します。 詳しくは、[&#x200B; レコードへのカバー画像の追加](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)を参照してください。

1. （オプション）サムネールアイコンにカーソルを合わせ、**詳細** ![詳細メニュー](assets/more-menu.png) > **サムネールを編集**&#x200B;をクリックして、サムネール画像を追加します。 詳しくは、[レコードへのサムネールの追加](/help/quicksilver/planning/records/add-thumbnails-to-records.md)を参照してください。

   Workfront では、変更を自動的に保存します。

1. （オプション）レコードのプレビューボックスの右上隅にある&#x200B;**リアルタイムインジケーター** ![&#x200B; リアルタイムインジケーターアイコン &#x200B;](assets/real-time-indicator-icon.png)をクリックし、**共同作業者を表示**&#x200B;設定を有効にして、他のユーザーがリアルタイムで編集しているフィールドを強調表示します。

   同時にレコードにアクセスするすべてのユーザーの名前とアバターがこの領域に表示されます。

   この設定を無効にすると、アバターと名前がリアルタイムインジケーター領域に表示され、編集中のフィールドはハイライト表示されません。

   ![&#x200B; リアルタイム インジケーターで拡張されたレコードのプレビューボックス &#x200B;](assets/real-time-indicator-expanded-record-preview-box.png)

1. （オプション） レコードの詳細ページ ![&#128279;](assets/export-icon-in-record-details-page.png)の&#x200B;**書き出し** メニュー書き出しアイコンをクリックして、レコードの詳細を書き出します。 詳しくは、[&#x200B; レコードの詳細の書き出し](/help/quicksilver/planning/records/export-the-record-page.md)を参照してください。

1. （オプション）レコードのプレビューの右上隅にある&#x200B;**新しいタブで開く** アイコン ![新しいタブアイコンで詳細を開く](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->をクリックして、新しいタブでレコードのページを開きます。 この記事の[レコードのページからレコードを編集](#edit-a-record-from-the-records-page)の節の説明に従って、レコードを引き続き編集します。

### レコードのページからレコードを編集

{{step1-to-planning}}

1. レコードを編集するワークスペースをクリックします

   ワークスペースが開き、レコードタイプがカードとして表示されます。

1. レコードタイプのカードをクリックします。

   レコードタイプのページが開きます。

1. 次のいずれかの操作を行います。

   * 任意のビューから、レコードのプレビューにアクセスします。この記事の「[&#x200B; ビューでレコードのプレビューからレコードを編集する](#edit-a-record-from-the-records-preview-in-a-view)」セクションで説明されているように、レコードのプレビューにアクセスし、レコードプレビューの右上隅にある「**新しいタブで開く**」アイコン「![新しいタブで詳細を開く」アイコン「](assets/open-details-in-a-new-tab-icon.png)<!--check the icon; they are changing it-->」をクリックして、レコードのページを新新新新タブ開開開きます。

   * **テーブル** ビューで、レコードの名前にカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-menu.png)をクリックしてから、**表示**&#x200B;をクリックします

     レコード行![&#128279;](assets/contextual-menu-for-record-row.png)の コンテキストメニュー

     レコードページが開きます。

     ![詳細ページ &#x200B;](assets/details-page.png)

1. （オプション）レコードのタイトルの右側にある&#x200B;**詳細** メニューをクリックし、**名前を変更**&#x200B;をクリックします。 これにより、レコードのタイトルとして表示されるフィールドが更新されます。

   レコードのタイトルは、テーブルビューで表示されるときのレコードのプライマリフィールドです。 詳しくは、[テーブルビューの管理](/help/quicksilver/planning/views/manage-the-table-view.md)を参照してください。

1. レコードページの編集可能なフィールドをクリックして編集します。

   >[!TIP]
   >
   >  次のフィールドは読み取り専用で、Workfront によって自動的に更新されるので、情報を編集できません。
   >  
   >  * レコードタイプを接続して作成されるリンクフィールド。 詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。
   >  * 次のタイプのフィールド：作成者、作成日、最終変更者、最終変更日、数式フィールド。

1. （オプション）表示されるフィールドの右側にある情報アイコンをクリックして、フィールドの説明を表示します。
1. （オプション）レコード名の左側にあるカラーサークルをクリックして、レコードカラーを変更します。
レコードは、作成時に自動的にカラーが割り当てられます。 **スウォッチ**&#x200B;または&#x200B;**カスタム**&#x200B;をクリックして、新しいカラーを選択します。

   ![&#x200B; レコードの詳細ボックスのカラーピッカーボックス &#x200B;](assets/color-picker-box-for-record-color-in-details-page.png)

1. （オプション）「**カバーを追加**」をクリックして、カバー画像をレコードに追加します

   または

   既存のカバー画像にカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-menu.png) > **アップロード**&#x200B;をクリックして、レコードの新しいカバー画像を追加します。

   詳しくは、[&#x200B; レコードへのカバー画像の追加](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)を参照してください。

1. （オプション）既存のサムネールまたは&#x200B;**サムネールアイコン** ![詳細ページ &#x200B;](assets/record-thumbnail-icon-on-details-page.png)のサムネールアイコンにカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-menu.png) > **サムネールを編集**&#x200B;をクリックして、レコードのサムネールを追加します。

   詳しくは、[&#x200B; レコードにサムネールを追加](/help/quicksilver/planning/records/add-thumbnails-to-records.md)を参照してください。

   Workfront では、変更を自動的に保存します。

1. （オプション）レコードのページの右上隅にある&#x200B;**リアルタイムインジケーター** ![&#x200B; リアルタイムインジケーターアイコン &#x200B;](assets/real-time-indicator-icon.png)をクリックし、**共同作業者を表示**&#x200B;設定を有効にして、他のユーザーがリアルタイムで編集しているフィールドを強調表示します。

   同時にレコードにアクセスするすべてのユーザーの名前とアバターがこの領域に表示されます。

   この設定を無効にすると、アバターと名前がリアルタイムインジケーター領域に表示され、編集中のフィールドはハイライト表示されません。

   ![&#x200B; リアルタイム インジケーターで拡張されたレコードのプレビューボックス &#x200B;](assets/real-time-indicator-expanded-record-preview-box.png)

1. （オプション） レコードの詳細ページ ![&#128279;](assets/export-icon-in-record-details-page.png)の&#x200B;**書き出し** メニュー書き出しアイコンをクリックして、レコードの詳細を書き出します。 詳しくは、[&#x200B; レコードの詳細の書き出し](/help/quicksilver/planning/records/export-the-record-page.md)を参照してください。


## 「計画」セクションのWorkfront オブジェクトからレコードを編集する

レコードをWorkfront オブジェクトに接続すると、オブジェクトの「計画」セクションからWorkfrontのWorkfront計画レコードを編集できます。

詳しくは、[Workfront オブジェクトからのレコード接続の管理](/help/quicksilver/planning/records/manage-records-in-planning-section.md)を参照してください。

## 値を更新する際に、1つまたは複数の選択フィールド設定を編集する

<!--some of this information is also available in Edit fields article - update both when necessary-->

1つまたは複数の選択フィールドの情報を更新すると、フィールドを編集することなく、フィールドに新しい選択肢を追加できます。

>[!IMPORTANT]
>
>この節で説明する機能は、テーブルビューでのみ使用できます。 1つまたは複数の選択フィールドが表示される他の領域では使用できません。

**例**

「新規」および「クローズ」の選択肢を持つ「ステータス」という単一選択フィールドがあり、進行中ステータスの選択肢を追加する場合があります。 次のいずれかの操作を行って、選択肢を追加できます。

* フィールドの編集。 詳しくは、[&#x200B; フィールドの編集](/help/quicksilver/planning/fields/edit-fields.md)を参照してください
* 以下の説明に従って、テーブルビューでレコードを編集する際に新しいオプションを追加します。

レコードを編集する際に、既存の選択フィールドに新しい選択肢を追加するには、次の手順に従います。

1. レコードタイプページに移動し、テーブルビューを開きます。
1. テーブルビューで選択肢を追加する1つまたは複数の選択フィールドを新しい列として追加します。 詳しくは、[フィールドの作成](/help/quicksilver/planning/fields/create-fields.md)を参照してください。
1. フィールドのセルをダブルクリックして、フィールドのインライン編集を開始します。
1. 追加する選択肢の名前を入力し、**選択肢を追加**&#x200B;をクリックします。

   ![&#x200B; テーブルビューの単一選択フィールドに選択肢を追加](assets/add-choice-in-table-view-for-single-select-field.png)

   新しい選択肢は、すぐに単一選択フィールドに追加されます。

   新しい選択肢の値も各選択肢に追加されます。 API呼び出しやその他の統合では、選択肢の値を使用できます。 詳しくは、[フィールドの作成](/help/quicksilver/planning/fields/create-fields.md)を参照してください。


