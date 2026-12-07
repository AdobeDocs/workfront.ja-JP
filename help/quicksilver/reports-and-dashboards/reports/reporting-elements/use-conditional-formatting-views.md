---
product-area: reporting
navigation-topic: reporting-elements
title: ビューでの条件付き形式の使用
description: レポートを Adobe Workfront の他のユーザーと共有する際は、レポートの表示をカスタマイズし、特定の情報を読みやすく、または目立つようにすることを検討します。
author: Courtney
feature: Reports and Dashboards
exl-id: 0ea65b3f-fbcf-40f4-a4d1-4dd91619c349
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/cMNwyF5C2ms3E-934ybXnVsq8SsoZGoHdlSsiDh8FCY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c6dd2ac5-f5bd-4e59-9101-25b156918623
    internal-label: Reports and dashboards
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4c642a8ef31f3b9a03288f2d74e704be6ee86c55
workflow-type: tm+mt
source-wordcount: '1148'
ht-degree: 94%
---
# ビューでの条件付き形式の使用

<!-- Audited: 11/2024 -->

レポートを Adobe Workfront の他のユーザーと共有する際は、レポートの表示をカスタマイズし、特定の情報を読みやすく、または目立つようにすることを検討します。

レポートの「詳細」タブは、特別な書式や条件付き書式をレポートのビューに追加することでカスタマイズできます。

レポートの作成について詳しくは、[カスタムレポートの作成](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-custom-report.md)の記事を参照してください。

レポートのビューで列を条件付きで書式設定することで、レポートの表示方法に影響を与えるルールを設定できます。 これらの条件やルールが満たされると、特別な書式が適用されます。

例えば、タスクの完了率が 20％未満の場合は、フィールドをハイライト表示して、太字、赤色、黄色の背景色で割合数を表示できます。

条件付き書式のビューでは、次のことが可能です。

* 列のヘッダーの変更。
* 列の値をカスタマイズしたテキストまたは画像への変更。
* フォントの種類、カラー、配置、背景色を変更して、フィールドの表示形式を設定。

レポートのビューで行った変更は、レポートの「詳細」タブでのみ有効になります。 これらの変更は、レポートの「概要」、「行列」または「グラフ」タブには影響しません。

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
   <td role="rowheader">Adobe Workfront プラン</strong></td> 
   <td> 
    <p>レポートビューの標準またはプラン</p>
    <p>リストビューのコントリビューターまたはリクエスト</p>
   </td>
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>フィルター、ビュー、グループへのアクセスを編集</p> <p>レポート、ダッシュボード、カレンダーへのアクセスの編集とレポートのビューの編集</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
    <td> <p>レポートのビューを作成または編集するために、レポートに対する管理権限</p> <p>ビューに対する権限を管理</p></td> 
   </td> 
  </tr> 
 </tbody> 
</table>

この表の情報について詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

ビューに条件付き書式を追加する前に、レポートを作成する必要があります。

レポートの作成について詳しくは、[レポートの作成](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-report.md)を参照してください。

## 条件付きで書式設定されたビューの作成

{{step1-to-reports}}

1. 条件付き書式のビューを作成するレポートの名前をクリックします。

   または

   「**新規レポート**」をクリックし、新規レポートを作成するオブジェクトタイプを選択します。

1. （条件付き）既存のレポートを編集する場合は、「**報告書アクション**」をクリックし、「**編集**」を選択します。

1. 「**カラム（表示）**」タブで、既存の列をクリックして選択するか、「**列を追加**」をクリックして列を作成します。
1. レポートビルダーの左上隅にある「**この列に表示**」フィールドで、新しい列に表示するフィールドを選択します。
1. 「**詳細オプション**」をクリックします。

1. 次の情報を指定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>カスタム列ラベル</strong></td> 
      <td> <p>列の名前を指定します。</p> <p>既存の列を編集する場合、ここで名前を指定すると、既存の列名が変更されます。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>フィールド形式</strong></td> 
      <td>列の値を表示する形式を選択します。 列フィールドに応じて、日付、数値または通貨の表示方法を設定できます。 すべての列にこのオプションが表示されるわけではありません。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>ダッシュボードにこのカラムを表示</strong></td> 
      <td>レポートをダッシュボードに配置する際に列を表示する場合は、このフィールドを選択します。 この列は、ダッシュボード以外でレポートを確認するときに常に表示されます。</td> 
     </tr> 
    </tbody> 
   </table>

1. 「**この列にルールを追加**」をクリックします。

   <!--
   <note type="note">
   You cannot apply conditional formatting to a User Team ID field. (NOTE: drafted this. Not sure why we have to single out just this one field?)
   </note>
   -->

1. **次の場合：**&#x200B;セクションで、列の条件文を設定します。

   例えば、「when the Task Percent Complete Equals (Case Sensitive) 50」などです。
1. **このようなフィールドを表示 :**&#x200B;セクションで、上で定義した条件が満たされた場合にこのフィールドがどのように表示されるかを指定します。

   次の情報を指定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>テキストの色</strong></td> 
      <td> <p>Select カラーセレクターを使用して、テキストが表示されるカラー。</p> <p><b>メモ</b></p> <p> フィールドにハイパーリンクが含まれている場合、テキストの色の選択はこのフィールドには適用されません。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>テキスト形式</strong></td> 
      <td>テキストを太字と斜体のどちらで表示するかを選択します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>テキストの配置</strong></td> 
      <td>テキストを列内で右、中央、左のどこに揃えるかを選択します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>背景</strong></td> 
      <td>Select カラーセレクターを使用して、テキストの背景色を指定します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>アイコンを表示</strong></td> 
      <td>この列の実際の値の代わりにアイコンを表示する場合は、16 個のアイコンの中から 1 つを選択します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>テキストを表示</strong></td> 
      <td> <p>この列の実際の値の代わりにカスタムラベルを表示するには、このオプションを選択します。 指定したフィールドに値の代わりに表示するテキストを指定します。</p> <p><b>重要</b></p> <p><strong> テキストを表示</strong>を選択すると、この列のテキストをインライン編集する機能が無効になります。<br>また、先行タスク列には組み込みロジックが含まれているため、その値を変更することはできません。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>行全体に適用</strong></td> 
      <td>選択した列にのみ設定を適用するのではなく、行全体に設定を適用する場合は、このオプションを選択します。</td> 
     </tr> 
    </tbody> 
   </table>

1. 「**ルールを追加**」をクリックします。\
   同じ列にルールを追加したり、他の列にルールを追加したりできます。

   ルールは作成された順序で適用されます。 これらは組み合わせて使用されますが、互いに上書きされることはありません。ただし、同じセルに対して、行ルールより列ルールが優先されます。

   **例 1**

   最初に、プロジェクトのステータスが作成中の場合、テキストの色が紫色と太字になることを示すルールを作成できます。 次に、タスク名が空白ではない場合に、テキストの色が赤色と斜体で、背景色が緑色であることを示す 2 つ目の規則を作成します。 この例では、次のようになります。

   * プロジェクトのステータスが作成中のタスクは、紫色と太字のテキストで表示されます。 タスク名が空白でない場合、タスクの背景は緑色になります。
   * プロジェクトステータスが作成中以外（およびタスク名が空白ではない）のタスクは、赤い斜体のテキストで緑の背景で表示されます。

   **例 2**

   プロジェクトの予定完了日の列について行全体に影響するルールを作成し、プロジェクトがキャンセルされた場合は、背景はグレーに変わります（例えば、プロジェクトのステータスが「無効」の場合）。 次に、プロジェクトの予定完了日が今日よりも前（プロジェクトが遅れている）の場合に、背景を赤色に変える列ルールを作成します。 この例では、キャンセルしたプロジェクトの完了日が遅れている場合、行の他のセルがグレーになっていても、セルは赤色で表示されます。 この書式を修正するには次のようにします。

   * 「予定完了日」の書式を編集し、遅れているプロジェクトの赤色の背景の列ルールを削除します。
   * 行ルールと同じ書式の列ルールを追加します（プロジェクトのステータスが無効の場合はグレーの背景。）
   * 遅れているプロジェクトで赤色の背景に対して、列の規則を再度追加します。
   * 規則とビューを保存すると、キャンセルされたプロジェクトには赤色の背景が適用されません。

1. 「**保存**」をクリックします。
1. 「**保存して閉じる**」をクリックします。\
   レポートでは、指定した条件が満たされた場合に、形式に対する変更が表示されます。
