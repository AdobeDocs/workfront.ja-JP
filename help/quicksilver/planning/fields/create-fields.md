---
title: フィールドを作成
description: Adobe Workfront プランニングでは、レコードタイプの種類ごとにカスタムフィールドを作成できます。 そしてフィールドを Workfront プランニングレコードに関連付けることができます。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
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
source-wordcount: '6351'
ht-degree: 33%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# フィールドの作成


<span class="preview">このページでハイライト表示されている情報は、まだ一般に利用できない機能を示します。 すべてのユーザーのプレビュー環境でのみ使用できます。 リリースからプレビューの後、高速リリースを有効にしたお客様は、同じ機能を毎月実稼動環境でも使用できます。</span>

<span class="preview">迅速リリースについて詳しくは、[組織での迅速リリースを有効または無効にする](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。</span>


{{planning-important-intro}}

Adobe Workfront プランニングでは、レコードタイプのカスタムフィールドを作成できます。 そしてフィールドを Workfront プランニングレコードに関連付けて、レコードの情報を強化できます。

レコードタイプに関連付けるフィールドを作成するには、まずレコードタイプを作成する必要があります。 詳しくは、[リクエストタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)を参照してください。

Workfront Planningでは、次の方法でフィールドを作成できます。

* [最初から](#create-fields-from-scratch)
* [レコードタイプの接続による](#create-fields-by-connecting-record-types)
* [レコードタイプの作成による](#create-fields-by-creating-a-record-type)
* [テンプレートからのワークスペースの作成による](#create-fields-by-creating-a-workspace-from-a-template)
* [ExcelまたはCSV ファイルを使用してレコードタイプを読み込む](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [既存のWorkfrontフィールドのコピーを](#create-fields-by-importing-them-from-workfront)

Workfront計画フィールドについて詳しくは、[Workfront計画フィールドの概要](/help/quicksilver/planning/fields/fields-overview.md)を参照してください。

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
   <td>   <p>ワークスペースに対する権限の管理</p>  
   <p>システム管理者は、作成しなかったワークスペースも含め、すべてのワークスペースに対する権限を持っています。</p>  </td> 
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
   <td><p> Standard </p>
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
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## レコードフィールドに関する考慮事項

* フィールドは、テーブルビューからのみ作成できます。
* 実稼動環境では、新しく追加されたフィールドが追加され、すべてのテーブルビューから表示されます。

  <span class="preview"> プレビュー環境では、新しく追加されたフィールドは、それらを含むすべてのテーブルビューで非表示フィールドとして追加されます。 新しいフィールドは、追加に使用するビューに表示されます。</span>
* レコードフィールドに関する考慮事項の一覧については、[Workfront計画フィールドの概要](/help/quicksilver/planning/fields/fields-overview.md)を参照してください。

## レコードタイプを連結してフィールドを作成する

2 つのレコードタイプ間で、または、1 つのレコードタイプと他のアプリケーションのオブジェクトタイプとの間で新しい接続を追加する際に、リンクされるレコードフィールドを作成できます。

Workfront Planningのレコードタイプの接続について詳しくは、[&#x200B; レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## レコードタイプを作成してフィールドを作成する

レコードタイプを作成すると、新しいレコードタイプに関連付けられた複数のフィールドもデフォルトで作成されます。 詳しくは、[レコードタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)を参照してください。

## テンプレートからワークスペースを作成することでフィールドを作成

テンプレートからワークスペースを作成する際に、Adobe Workfront プランニングはレコードタイプ用のフィールドを作成します。

詳しくは、[ワークスペースの作成](/help/quicksilver/planning/architecture/create-workspaces.md)を参照してください。



## CSVまたはExcel ファイルからレコードタイプを読み込む際にフィールドを作成する

CSVまたはExcel ファイルを使用してレコードタイプを読み込むと、フィールドを読み込むことができます。

詳しくは、[リクエストタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)を参照してください。

## Workfrontからフィールドを読み込んで作成する

>[!IMPORTANT]
>
>Workfrontからフィールドを読み込んでフィールドを作成することは、スタンドアロン製品としてPlanningを購入したお客様には使用できません。

既存のWorkfront フィールドのコピーを読み込むことができます。

Workfrontからフィールドを読み込むと、Workfront計画レコードタイプの各フィールドのコピーが作成されます。

フィールドをコピーした後、フィールドは互いに独立し、情報を交換しません。

詳しくは、[Workfrontからのフィールドの読み込みを参照してください](/help/quicksilver/planning/fields/import-fields-from-workfront.md)。


## フィールドを最初から作成 {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. フィールドを作成するレコードを持つワークスペースをクリックします。

   ワークスペースが開き、レコードタイプが表示されます。

   >[!TIP]
   >
   >実稼動環境のセカンダリワークスペースに、グローバルレコードタイプのフィールドを作成することはできません。
   >
   ><span class="preview"> プレビュー環境のセカンダリワークスペースで、グローバルレコードタイプのフィールドを作成できます。 セカンダリワークスペースにローカルなフィールドは、そのワークスペースからのみ表示されます。</span>


1. レコードタイプのカードをクリックします。

   そのレコードタイプに関連付けられている既存のすべてのレコードが、テーブルビューの行に表示されます。

   >[!TIP]
   >
   >    レコードが表示されない場合は、まだレコードが存在しないか、画面に表示される内容を制限するフィルターが適用されている可能性があります。

   レコードタイプに関連付けられている既存のすべてのフィールドが、テーブルビューの列に表示されます。

   >[!TIP]
   >
   >    一部のフィールドは非表示になっている可能性があります。 「フィールド」をクリックし、テーブルビューで列として表示するフィールドの切り替えスイッチを有効にします。

1. テーブルビューの右上隅にある&#x200B;**+** アイコンをクリックします

   または

   任意の列のヘッダーにカーソルを合わせ、フィールド名の後にある下向き矢印をクリックし、**左に挿入**&#x200B;または&#x200B;**右に挿入**&#x200B;をクリックして新しいフィールドを追加します。
1. 「**新しいフィールド**」タブで、「**フィールドタイプ**」ボックスからフィールドタイプを検索するか、次のフィールドタイプの中から選択します。

   **新規フィールド** タブで、関連するキーワードを使用して&#x200B;**フィールドタイプ** ボックスでフィールドタイプを検索するか、以下に示すフィールドタイプから選択します。

   >[!TIP]
   >
   >    「予算」を入力すると、数値と通貨のフィールドタイプが短いリストで表示されます。



   * [1 行テキスト](#single-line-text)
   * [段落](#paragraph)
   * [複数選択](#multi-select)
   * [単一選択](#single-select)
   * [日付](#date)
   * [数値](#number)
   * [パーセンテージ](#percentage)
   * [通貨](#currency)
   * [チェックボックス](#checkbox)
   * [式](#formula)
   * [ユーザー](#people)
   * [作成者](#created-by)
   * [作成日](#created-date)
   * [最終変更者](#last-modified-by)
   * [最終変更日](#last-modified-date)
   * [レコード ID](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* フィールド名は、レコードタイプごとに一意である必要があります。
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* フィールドのフィールドタイプは、保存すると変更できません。
   >
   >* 任意のフィールドタイプ名に関連する可能性のあるキーワードを使用できます。 例えば、「予算」を検索すると、数値または通貨フィールドタイプが表示されます。

1. 以下の節の説明に従って、各フィールドの追加に進みます。
1. （オプションおよび条件付き）フィールドを追加した後、テーブルビューの列ヘッダーのフィールド名にカーソルを合わせて、**詳細** ドロップダウンメニューをクリックし、**フィールドを編集**&#x200B;してフィールドを編集します。

   詳しくは、[&#x200B; フィールドの編集](/help/quicksilver/planning/fields/edit-fields.md)を参照してください。
1. （オプションおよび条件付き）フィールドを追加した後、テーブルビューの列ヘッダーのフィールド名にカーソルを合わせて、**詳細** ドロップダウンメニューをクリックし、**削除**&#x200B;してフィールドを削除します。

   詳しくは、[&#x200B; フィールドの削除](/help/quicksilver/planning/fields/delete-fields.md)を参照してください。

1. （オプションおよび条件付き）フィールドを追加した後、テーブルビューの列ヘッダーのフィールド名にカーソルを合わせて、**詳細** ドロップダウンメニューをクリックし、**フィールドを共有**&#x200B;してフィールドを共有します。

   詳しくは、[&#x200B; フィールドの共有](/help/quicksilver/planning/access/share-fields.md)を参照してください。

### 1 行テキスト {#single-line-text}

1 行テキストフィールドは、限られた英数字の情報を取り込みます。 例えば、所有者、関係者、チームまたは組織単位の情報を 1 行テキストフィールドに取り込むことができます。 1 行テキストフィールドのコンテンツは、1,000 文字までです。<!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**1 行テキスト**&#x200B;フィールドタイプを選択します。

   ![1行のテキストフィールドの種類](assets/single-line-text-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: レコードのテーブルまたは詳細ページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列ヘッダーにカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。

   * <span class="preview">**このフィールドの値をすべてのレコードに対して一意にする**：このタイプのすべてのレコードのフィールド値を一意にする場合は、この設定を有効にします。 例えば、このフィールドにシリアルコードなどの一意のテキスト識別子が格納されている場合、コードは各レコードに対して一意である必要があります。 フィールドがグローバルレコードタイプのセカンダリレコードスペースに読み込まれる場合、フィールド制限はセカンダリワークスペースにも適用されます。 ただし、値は、同じワークスペースに属するレコードに対してのみ制限されます。 レコードを作成または編集すると、重複する値が警告とともにハイライト表示されます。 この警告は、作成または編集方法に関係なく、すべてのレコードに適用されます（手動、読み込み、リクエストフォーム、またはWorkfront MCP サーバーの使用）。</span>

   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。
1. 「**作成**」をクリックします。

   新しい1行のフィールドがレコードタイプに列として追加され、その値をレコードに関連付けることができます。


### 段落 {#paragraph}

段落フィールドは、「説明」フィールドと同様に、レコードに関する追加の英数字情報を取り込みます。

>[!TIP]
>
>* 1つのレコードタイプに対して、最大20個の段落フィールドを設定できます。
>
>* 段落フィールドのコンテンツは、10,000 文字までです。
>* リッチテキスト形式を使用して、テーブルビューやレコードの詳細ページに表示される際に、段落フィールドの内容を向上させることができます。 詳しくは、[レコードの編集](/help/quicksilver/planning/records/edit-records.md)を参照してください。
>


1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**段落**&#x200B;フィールドタイプを選択します。

   ![段落フィールドタイプ &#x200B;](assets/paragraph-field-type.png)


1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: レコードのテーブルまたは詳細ページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。
1. 「**作成**」をクリックします。

   新しい段落フィールドが列としてレコードタイプに追加され、その値をレコードに関連付けることができます。


### 複数選択 {#multi-select}

複数選択フィールドを使用すると、ドロップダウンメニューから複数のオプションを選択して、追加情報を任意の形式で取り込むことができます。

>[!NOTE]
>
>この節で説明する機能に加えて、レコードの複数選択フィールド値をインラインで編集する際に、テーブルビューで新しい選択肢を追加できます。 詳しくは、[&#x200B; レコードの編集](/help/quicksilver/planning/records/edit-records.md)の「単一選択または複数選択フィールドに関する情報の編集」の節を参照してください。
>

1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**複数選択**&#x200B;フィールドタイプを選択します。

   ![複数選択フィールドの種類](assets/multi-select-field-type.png)


1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: レコードのテーブルまたは詳細ページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **選択肢**：このフィールドを更新する際にユーザーが選択できるオプション。 各選択肢の名前には、数字と文字の両方を使用できます。
1. 「**選択肢を追加**」をクリックして、選択肢を追加します。 複数選択フィールドに追加できる選択肢の数に制限はありません。
1. （オプション）各選択肢を希望の順序で手動でドラッグ＆ドロップするか、
   選択肢を自動的にアルファベット順に表示する場合は、「**A ～ Z の順に選択肢を並べ替える**」オプションを選択します。<!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. （オプション）選択肢を削除するには、その右側にある&#x200B;**x** アイコンをクリックします。
1. 選択肢の左側にあるカラースウォッチをクリックしてカラーセレクターを展開し、各オプションの色をカスタマイズします。

1. **スウォッチ**&#x200B;をクリックして、定義済みのカラーを選択します

   または

   **カスタム**&#x200B;をクリックして、カラーピッカーまたは16進数コードを使用してカスタムカラーを選択します。
1. カラーボックスの外側をクリックして閉じます。

1. 「**デフォルトの選択肢**」フィールドで、このフィールドにデフォルトで表示する選択肢を選択します。 複数の選択肢を選択できます。 ユーザーは、このフィールドを更新する際に、デフォルトの選択肢を削除できます。

1. 「**作成**」をクリックします。

   新しい複数選択フィールドがレコードタイプに列として追加され、その値をレコードに関連付けることができます。

1. （オプション）テーブルビューでフィールド名にカーソルを合わせ、フィールド名の右側にあるドロップダウンメニューをクリックし、**フィールドを編集**&#x200B;をクリックします。
1. **値を表示**&#x200B;設定をオンにして、各選択肢の値を表示します。 値は、Workfront データベースに表示される各選択肢の名前です。

   >[!NOTE]
   >
   >* Workfrontは、各選択肢に一意の値を割り当てます。
   >
   >* 値は小文字の選択肢名と一致します。 複数の単語はアンダースコアで区切られます。
   >
   >* 値は複数のフィールド間で繰り返すことができますが、1つのフィールドに対して一意である必要があります。
   >
   > ![値を表示トグル &#x200B;](assets/show-values-toggle-and-choices-with-values.png)

1. （オプション） API呼び出しやその他の統合で選択肢の値を使用します。
1. 他のユーザーがこのフィールドに対して持つ権限を示すために、**フィールドアクセス** フィールドを更新します。

### 単一選択 {#single-select}

単一選択フィールドでは、ドロップダウンメニューから 1 つのオプションを選択することで、追加情報を任意の形式で取り込むことができます。

>[!NOTE]
>
>この節で説明する機能に加えて、レコードの単一選択フィールド値をインラインで編集する際に、テーブルビューで新しい選択肢を追加できます。 詳しくは、[&#x200B; レコードの編集](/help/quicksilver/planning/records/edit-records.md)の「単一選択または複数選択フィールドに関する情報の編集」の節を参照してください。
>

1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**単一選択**&#x200B;というフィールドタイプを選択します。

   ![&#x200B; フィールドの種類を選択](assets/single-select-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: レコードのテーブルまたは詳細ページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **選択肢**：フィールドを保存した後、ドロップダウンメニューから選択できるオプション。 各選択肢の名前には、数字と文字の両方を使用できます。

1. 「**選択肢を追加**」をクリックして、選択肢を追加します。 単一選択フィールドに追加できる選択肢の数に制限はありません。
1. （オプション）各選択肢を希望の順序で手動でドラッグ＆ドロップするか、選択肢を自動的にアルファベット順に表示する場合は、「**A ～ Z の順に選択肢を並べ替える**」オプションを選択します。<!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. （オプション）選択肢を削除するには、その右側にある&#x200B;**x** アイコンをクリックします。
1. 選択肢の左側にあるカラースウォッチをクリックしてカラーセレクターを展開し、各オプションの色をカスタマイズします。
1. **スウォッチ**&#x200B;をクリックして、定義済みのカラーを選択します

   または

   **カスタム**&#x200B;をクリックして、カラーピッカーまたは16進数コードを使用してカスタムカラーを選択します。

1. 「**デフォルトの選択肢**」フィールドで、このフィールドにデフォルトで表示する選択肢を選択します。 選べる選択肢は1つだけです。 ユーザーは、このフィールドを更新する際に、デフォルトの選択肢を削除できます。

1. カラーボックスの外側をクリックして閉じます。
1. 「**作成**」をクリックします。

   新しい単一選択フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

1. （オプション）テーブルビューでフィールド名にカーソルを合わせ、フィールド名の右側にあるドロップダウンメニューをクリックし、**フィールドを編集**&#x200B;をクリックします。
1. **値を表示**&#x200B;設定をオンにして、各選択肢の値を表示します。 値は、Workfront データベースに表示される各選択肢の名前です。

   >[!NOTE]
   >
   >* Workfrontは、各選択肢に一意の値を割り当てます。
   >
   >* 値は小文字の選択肢名と一致します。 複数の単語はアンダースコアで区切られます。
   >
   >* 値は複数のフィールド間で繰り返すことができますが、1つのフィールドに対して一意である必要があります。
   >
   > ![値を表示トグル &#x200B;](assets/show-values-toggle-and-choices-with-values.png)

1. （オプション） API呼び出しやその他の統合で選択肢の値を使用します。
1. 他のユーザーにこのフィールドに対する権限を示すために、**フィールドアクセス**&#x200B;を更新します。

### 日付 {#date}

日付フィールドを使用すると、追加情報を日時形式で取り込むことができます。

1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**日付**&#x200B;フィールドタイプを選択します。

   ![日付フィールドタイプ &#x200B;](assets/date-field-type.png)


1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **日付形式**：このフィールドに表示する日付形式のタイプ。<!--update this casing - submitted bug for it-->
   * 次の形式から選択します。
     * **ショート**: 2026年6月9日
     * **Medium**: 2026年6月9日
     * **長い** 2026年6月9日（PT）
     * **時刻を含める**: タイムスタンプを含める場合は、このオプションを選択します。 これはデフォルトでは選択されていません。 フィールドを保存した後は、時間を含めることはできません。

   * 次のオプションから選択します。

     * **24hr**：例：18:00
     * **12hr**：例：午後6:00
     * **すべてのユーザーに同じタイムゾーンを表示**&#x200B;してから、**タイムゾーン**&#x200B;を選択します。ユーザーのタイムゾーンに関係なく、フィールドを表示しているすべてのユーザーに同じタイムスタンプを表示する場合は、これを選択します。 選択したタイムゾーンがこのフィールドの列ヘッダーに追加されます。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。

1. 「**作成**」をクリックします。

   新しい日付フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### 数値 {#number}

数値フィールドタイプは、情報を数値形式で取り込みます。

>[!TIP]
>
>数値フィールドは、リクエストフォームビルダーで1行のテキストフィールドタイプとして表示されます。
>
>ただし、フィールド形式は保持され、これらのフィールドの値は、リクエストの送信後、レコードタイプおよびリクエストの詳細ページに数値として表示されます。
>詳しくは、[Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md)でのリクエストフォームの作成と管理を参照してください。


1. この記事の[フィールドを最初から作成](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**数値**&#x200B;フィールドタイプを選択します。

   ![数値フィールドの種類](assets/number-field-type.png)
1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。

   * <span class="preview">**このフィールドの値をすべてのレコードに対して一意にする**：このタイプのすべてのレコードのフィールド値を一意にする場合は、この設定を有効にします。 例えば、このフィールドにシリアル番号などの一意の番号識別子が格納されている場合、番号は各レコードに対して一意である必要があります。 フィールドがグローバルレコードタイプのセカンダリレコードスペースに読み込まれる場合、フィールド制限はセカンダリワークスペースにも適用されます。 ただし、値は、同じワークスペースに属するレコードに対してのみ制限されます。 レコードを作成または編集すると、重複する値が警告とともにハイライト表示されます。 この警告は、作成または編集方法に関係なく、すべてのレコードに適用されます（手動、読み込み、リクエストフォーム、またはWorkfront MCP サーバーの使用）。</span>

   * **Precision**: フィールドに記録する小数点以下桁の数。 小数点以下桁を6つまで表示できます。
   * **負の数を許可**：このフィールドで負の数値を許可する場合は、このオプションを選択します。 このオプションは、デフォルトで無効になっています。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。

   >[!NOTE]
   >
   >    「負の数を許可」を選択し、フィールドが関連付けられているレコードに負の値が格納されている場合、今後この設定の選択は解除できなくなります。

1. 「**作成**」をクリックします。

   新しい数値フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### パーセンテージ {#percentage}

パーセンテージフィールドタイプでは、パーセント記号が後ろに付いた数値書式の情報を取り込みます。

>[!TIP]
>
>パーセンテージフィールドは、リクエストフォームビルダーで1行のテキストフィールドタイプとして表示されます。
>
>ただし、フィールド形式は保持され、これらのフィールドの値は、リクエストの送信後、レコードタイプおよびリクエストの詳細ページにパーセンテージとして表示されます。
>詳しくは、[Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md)でのリクエストフォームの作成と管理を参照してください。


1. この記事の[フィールドを最初から作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**パーセント**&#x200B;フィールドタイプを選択します。

   ![割合フィールドタイプ &#x200B;](assets/percentage-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **Precision**: フィールドに記録する小数点以下桁の数。 小数点以下桁を6つまで表示できます。
   * **負の数を許可**：このフィールドで負の割合の値を許可する場合は、このオプションを選択します。 このオプションは、デフォルトで無効になっています。

     >[!NOTE]
     >
     >「負の数を許可」を選択し、フィールドが関連付けられているレコードに負の値が格納されている場合、今後この設定の選択は解除できなくなります。

   * **別名で表示**: ドロップダウンメニューから、テーブルビューでのパーセント値の表示方法を選択します。 次のオプションから選択します。
     * **数値**: パーセント値は、数字の後にパーセント記号が表示されます。
     * **棒**：パーセント値は、パーセント番号の横に棒グラフとして表示されます。 バーの塗りの色は、パーセント値を示します。 これはデフォルトの選択です。
     * **円**：パーセント値は、パーセント番号の横にある円のアウトラインとして表示されます。 円のアウトラインの塗りのカラーは、パーセント値を示します。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。

   >[!NOTE]
   >
   >* 「別名で表示」フィールドで選択した内容は、テーブルビューに表示されるパーセント値にのみ適用されます。 フィールドのパーセント値は、数値として表示され、その後にWorkfront Planningの他の場所でパーセント記号が表示されます。 これは、他のレコードのテーブルビューにルックアップフィールドとして表示されるパーセンテープフィールドにも適用されます。
   >* 後でフィールドを編集する際に、「選択範囲として表示」を変更できます。

1. 「**作成**」をクリックします。

   新しいパーセンテージフィールドがレコードタイプに列として追加され、その値をレコードに関連付けることができます。

### 通貨 {#currency}

通貨フィールドタイプでは、通貨記号が前に付いた数値書式の情報を取り込みます。

>[!TIP]
>
>通貨フィールドは、リクエストフォームビルダーで1行テキストフィールドタイプとして表示されます。
>
>ただし、フィールド形式は保持され、これらのフィールドの値は、リクエストの送信後、レコードタイプおよびリクエストの詳細ページに通貨として表示されます。
>詳しくは、[Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md)でのリクエストフォームの作成と管理を参照してください。

1. この記事の[フィールドを最初から作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**通貨**&#x200B;フィールドタイプを選択します。

   ![通貨フィールドの種類](assets/currency-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **通貨**：このフィールドに表示する通貨のタイプ。 これは国際標準化機構（ISO）による通貨のリストです。
   * **Precision**: フィールドに記録する小数点以下桁の数。 6 桁まで表示できます。

   <div class="preview">

   * **財務データ アクセスの種類**: ユーザーがこのフィールドを表示または編集する前に、アクセス レベルで保持する必要がある財務データへのアクセスの種類のオプションは、Selectです。 Selectを以下のオプションから選択します。

     * **権限は必要ありません**：このフィールドにアクセスするには、財務データへのアクセス権は必要ありません。
     * **一般**: **一般財務を表示**&#x200B;している場合、フィールドを表示できます。が&#x200B;**一般財務を編集**&#x200B;している場合、フィールド値を編集できます。
     * **請求**: **請求料**&#x200B;を表示している場合は、フィールドを表示できます。請求料&#x200B;**を**&#x200B;編集している場合は、フィールド値を編集できます。
     * **コスト**: **表示コスト率**&#x200B;を持っている場合、フィールドを表示できます。が&#x200B;**コスト率を編集**&#x200B;している場合、フィールド値を編集できます。

   </div>

   >[!NOTE]
   >
   ><span class="preview">通貨タイプのフィールドのみが財務データに対する権限を必要とします。 詳しくは、[財務データへのアクセス権の付与](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md)を参照してください。</span>


   * **負の数を許可**：このフィールドで負の通貨の値を許可する場合は、このオプションを選択します。 このオプションは、デフォルトで無効になっています。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。

   >[!NOTE]
   >
   >    「負の数を許可」を選択し、フィールドが関連付けられているレコードに負の値が格納されている場合、今後この設定の選択は解除できなくなります。

1. 「**作成**」をクリックします。

   新しい通貨フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### チェックボックス

チェックボックスフィールドタイプを使用すると、レコードに単一のチェックボックスオプションを追加できます。 このフィールドを使用して、特定のレコードの特定の属性またはステータスを示すことができます。 例えば、各レコードのトラッキング完了、承認またはその他のバイナリ属性のフラグとして使用できます。

1. この記事の[最初からフィールドを作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**チェックボックス**&#x200B;フィールドタイプを選択します。

   ![&#x200B; チェックボックス フィールドの種類](assets/checkbox-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。
1. 「**作成**」をクリックします。

   新しいチェックボックスフィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### 式

数式フィールドは、レコードタイプの他のフィールドの既存の値と、既存の値の計算方法を示す関数を使用して、新しい値を生成します。

詳しくは、[式フィールドの概要](/help/quicksilver/planning/fields/formula-fields.md)を参照してください。

1. この記事の[フィールドを最初から作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**式**&#x200B;フィールドタイプを選択します。

   ![式のリストを含む新しい数式フィールド &#x200B;](assets/new-formula-field-with-list-of-expressions.png)

1. 次の情報を「**新規フィールド**」タブに追加します。

   * **名前**：新しいフィールドの名前を入力します。
   * **説明**：新しいフィールドに関する情報を追加します。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **式**：少なくとも 1 文字を入力し始めて式にアクセスし、式がリストに表示されたら選択します。
   * **フィールドアクセス**：他のユーザーがこのフィールドに対して持つ権限を示します。

1. 選択した式をクリックすると、定義が表示され、書式が表示されます。

   ![数式の説明](assets/description-of-formula-expression.png)

   サポートされている式について詳しくは、[式フィールドの概要](/help/quicksilver/planning/fields/formula-fields.md)を参照してください。


   >[!TIP]
   >
   >自分自身または共有フィールドへの循環参照を引き起こす可能性のある数式フィールドを編集または作成すると、警告メッセージが表示されます。 自身を参照する数式フィールドや、計算で参照される項目を参照する数式フィールドは保存できません。


1. Workfront Planningに表示されるフィールド名を追加して、数式で参照します。

   >[!NOTE]
   >
   >* 複数選択タイプのフィールドは、式に追加できません。
   >
   >
   >* Workfront Planningで表示される数式に含めるフィールドの名前を入力する必要があります。 Workfront テキストモードの構文とワイルドカードは、Workfront Planningの数式ではサポートされていません。
   >
   >* 現在のレコードタイプから最大4つのフィールド（およびオブジェクト）を参照できます。 例えば、アクティビティレコードタイプ（1）の数式フィールドを作成し、アクティビティがWorkfront プロジェクト（3）に接続されているCampaign レコードタイプ（2）に接続されている場合、アクティビティレコードタイプ用に作成する数式でプロジェクトの「予算」フィールド（4）を参照できます。
   >
   >![数式のプロジェクト予算の例4つのフィールドが削除されました](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. （オプション）「**最大化**」をクリックして、大きな領域で数式ボックスを開きます。

   「数式」ボックスが大きなウィンドウで開きます。
1. （オプションおよび条件付き）大きな領域で数式ボックスを開いた場合は、**最小化**&#x200B;をクリックして、元の数式フィールドボックスに戻ります。

1. 「**形式**」フィールドで、次の選択肢から選択して、数式タイプフィールドに表示される結果の形式を特定します。

   * **テキスト**：数式フィールドの結果はプレーンテキストとして表示されます。
   * **数値**：数式フィールドの結果が数値として表示されます。
   * **パーセント**：数式フィールドの結果は、数字の後にパーセント記号が表示されます。
   * **通貨**：数式フィールドの結果は、通貨記号の前または後に数値として表示されます。
   * **タグ**：数式フィールドの結果は、オブジェクトの名前を持つタグとして表示されます。

     >[!TIP]
     >
     >配列を表示するフィールドのタグをお勧めします。 この場合、各配列メンバーは個別のタグとして表示されます。

     タグが選択された数式フィールド形式リストがハイライト表示されます![&#128279;](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **日付**：数式フィールドの結果が日付として表示されます。

     結果がどのように表示されるかのプレビューは、**形式** フィールドの下に表示されます。

     >[!WARNING]
     >
     >数式の結果が選択した形式と一致しない場合、フィールドにはエラーメッセージが表示されます。

1. &#x200B;
   * 他のユーザーがこのフィールドに対して持つ権限を示すために、**フィールドアクセス** フィールドを更新します。

1. 「**作成**」をクリックします。

   新しい数式フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### ユーザー

「人物」フィールドタイプを使用して、ユーザーをレコードに追加できます。 これは先行入力フィールドで、Workfront インスタンスに既に存在するユーザー<!--, roles, or teams-->のみを追加できます。

>[!TIP]
>
>* 「人物」フィールドにユーザーの名前を追加すると、そのユーザーのプライマリジョブロールと電子メールもフィールドに表示されます。 ユーザーの電子メールを表示するには、アクセスレベルのUsers オブジェクトで「連絡先情報を表示」設定を有効にする必要があります。
>
>* Adobe Admin Consoleに追加されたユーザーのみが、「人物」フィールドに表示されます。 Workfront ユーザーは、「人物」フィールドに追加しようとすると表示されません。
>
>* 人物フィールドは、リクエストフォームビルダーで参照（または接続）フィールドタイプとして表示されます。
>
>詳しくは、[Adobe Workfront Planning](/help/quicksilver/planning/requests/create-request-form.md)でのリクエストフォームの作成と管理を参照してください。

1. この記事の[最初からフィールドを作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、**ユーザー**&#x200B;フィールドタイプを選択します。

   ![人物フィールドタイプ &#x200B;](assets/people-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。
   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **複数の値を許可**：ユーザーがこのフィールドに複数のユーザーを追加できるようにする場合は、このオプションを選択します。 このオプションは、デフォルトで無効になっています。

   >[!NOTE]
   >
   >    「複数の値を許可」を選択し、フィールドが関連付けられたレコードに複数のユーザーが格納されている場合、今後このフィールドの編集時にこの設定の選択を解除することはできなくなります。

1. **デフォルトユーザー**&#x200B;または&#x200B;**デフォルトユーザー** フィールドで、このフィールドにデフォルトで表示するユーザーを選択します。

   **複数の値を許可**&#x200B;設定も選択した場合は、複数のユーザーを選択できます。

   ユーザーは、このフィールドを更新する際に、デフォルトユーザーを削除できます。

   >[!TIP]
   >
   >この設定でデフォルトユーザーとして選択したユーザーを非アクティブ化すると、ユーザーの名前がデフォルトとして保持されます。 非アクティブ化されたユーザーがフィールド値から削除されることはなく、ユーザーが非アクティブ化されたことを示す他のユーザーの表示もありません。

1. 他のユーザーがこのフィールドに対して持つ権限を示すために、**フィールドアクセス** フィールドを更新します。

1. 「**作成**」をクリックします。

   新しいPeople-type フィールドは、レコードタイプに列として追加され、その値をレコードに関連付けることができます。

### 作成者

「作成者」フィールドタイプを使用すると、レコードを作成したユーザーをレコードに追加できます。 これは読み取り専用フィールドであり、レコードの作成時にログインしたユーザーの名前が自動的に入力されます。

1. この記事の[最初からフィールドを作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、「**作成者**」フィールドタイプを選択します。

   ![&#x200B; フィールドタイプで作成](assets/created-by-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--this might change and they might prepopulate it with "Created by"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。

1. 「**作成**」をクリックします。

   新しい「作成者」タイプフィールドがレコードタイプに列として追加され、その値には各レコードを作成したユーザーの名前が事前入力されます。


### 作成日

「作成日」フィールドタイプを使用して、レコードが作成された日付をレコードに追加できます。 これは読み取り専用フィールドであり、レコードが作成された日付（およびオプションで時刻）が自動的に入力されます。

1. この記事の[フィールドを最初から作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、「**作成日**」フィールドタイプを選択します。

   ![日付フィールドの種類](assets/created-date-field-type.png)を作成しました

   <!--check the image above - added bug fix for UI text changes-->

1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--this might change and they might prepopulate it with "Created date"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **日付形式**：次の形式から選択します。

     * **ロケール**：ブラウザーのロケールに一致します。
     * **標準**：例：2023/05/16
     * **長い形式**：例：2023年5月16日
     * **ヨーロッパ式**：例：16/05/2023
     * **ISO**：例：2023-05-16
   * **時刻を含める**: タイムスタンプを含める場合は、このオプションをSelectします。 これはデフォルトでは選択されていません。 フィールドを保存した後は、時間を含めることはできません。

     次のオプションから選択します。

     * **24hr**：例：18:00
     * **12hr**：例：午後6:00

1. 「**作成**」をクリックします。

   新しい「作成日」タイプフィールドがレコードタイプに列として追加され、その値にはレコードが作成された日付（または日付と時刻）が事前入力されます。

### 最終変更者

「最終更新者」フィールドタイプを使用すると、レコードを最後に更新したユーザーをレコードに追加できます。 これは読み取り専用フィールドであり、レコードが最後に更新されたときにログインしたユーザーの名前が自動的に入力されます。

1. この記事の[最初からフィールドを作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、「**最終更新者**」フィールドタイプを選択します。

   ![&#x200B; フィールドタイプ別に最終変更](assets/last-modified-by-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--this might change and they might prepopulate it with "Created by"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。

1. 「**作成**」をクリックします。

   新しい「最終更新者」タイプフィールドがレコードタイプに列として追加され、その値には、各レコードを最後に更新したユーザーの名前が事前入力されます。

### 最終変更日

「最終更新日」フィールドタイプを使用すると、レコードが最後に更新された日付をレコードに追加できます。 これは読み取り専用フィールドであり、レコードが最後に更新された日付（およびオプションで時刻）を自動的に入力します。

1. この記事の[フィールドを最初から作成する](#create-fields-from-scratch)の節の説明に従ってフィールドの作成を開始し、「**最終更新日**」フィールドタイプを選択します。

   ![最終変更日フィールドの種類](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。<!--this might change and they might prepopulate it with "Created date"-->
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。
   * **日付形式**：次の形式から選択します。

     * **ロケール**：ブラウザーのロケールに一致します。
     * **標準**：例：2023/05/16
     * **長い形式**：例：2023年5月16日
     * **ヨーロッパ式**：例：16/05/2023
     * **ISO**：例：2023-05-16
   * **時刻を含める**: タイムスタンプを含める場合は、このオプションを選択します。 これはデフォルトでは選択されていません。 フィールドを保存した後は、時間を含めることはできません。

     次のオプションから選択します。

     * **24hr**：例：18:00
     * **12hr**：例：午後6:00

1. 「**作成**」をクリックします。

   新しい「最終更新日タイプ」フィールドがレコードタイプの列として追加され、その値にはレコードが最後に更新された日付（または日付と時刻）が事前入力されます。
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## レコード ID

「レコード ID」フィールドタイプを使用すると、各レコードのシステム生成の読み取り専用IDを表示できます。

レコード ID フィールドを作成すると、英数字が自動的に入力されます。 数式フィールドやAPI統合で使用し、各レコードを一意に識別できます。

レコード ID フィールドの値を手動で変更することはできません。

1. この記事の「[&#x200B; ゼロからフィールドを作成](#create-fields-from-scratch)」の節で説明されているようにフィールドの作成を開始し、**レコード ID** フィールドタイプを選択します。

   ![&#x200B; レコード ID フィールドの種類](assets/record-id-field-type.png)

1. 「**新しいフィールド**」タブで次の情報を追加します。

   * **名前**: テーブルまたはレコードページに表示されるフィールドの名前。
   * **説明**：フィールドに関する追加情報。 フィールドの説明は、テーブル内のフィールドの列にカーソルを合わせたときや、レコードの詳細ページのフィールド名の横にある情報アイコンをクリックしたときに表示されます。

1. 「**作成**」をクリックします。

   新しいレコード ID タイプ フィールドは、レコードタイプに列として追加され、その値には英数字が事前に入力されます。

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




