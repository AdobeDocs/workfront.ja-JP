---
title: 数式定数の作成と使用
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 数式定数は、計算フィールドで参照できる、グローバルに定義された再利用可能な式です。
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 6%
---
# 数式定数の作成と使用

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

数式定数は、Adobe Workfrontの計算フィールドで参照できる、グローバルに定義された再利用可能な式です。

計算フィールドと同様に、数式定数には3つのコンポーネントがあります。

* **名前：**&#x200B;定数を作成した後に変更できない一意のID。
* **式：**&#x200B;有効な数式式です。
* **説明：** （オプション）数式定数の目的。

式が特定のカスタムフォーム内で定義される計算フィールドとは異なり、数式定数はグローバルに定義されます。 計算ロジックを複製することなく、複数のカスタムフォームで同じ式を再利用できます。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront パッケージ</td> 
   <td><p>任意</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront プラン</td> 
   <td><p>標準</p>
       <p>プラン</p></td>
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td> <p>カスタムフォームへの管理アクセス権</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 数式定数の作成

{{step-1-to-setup}}

1. 左側のパネルで、「**カスタムForms**」、「**数式定数**」の順にクリックします。

   「数式定数」ページには、既存の数式定数のリストが表示されます。

1. **新しい数式定数**&#x200B;をクリックします。
1. 数式定数の一意の名前を入力します。

   数式定数を保存した後で名前を変更することはできません。
1. 有効な式を入力してください。
1. （オプション）説明を入力します。
1. 「**保存**」をクリックします。

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**例：**&#x200B;次の数式定数は、プロジェクトの予定開始日からカスタムリリース日までの日数を計算します。
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">名前</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">式</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">説明</td><td>予定開始日からリリース日までの日数を計算します。</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>この式は、ネイティブフィールド （`plannedStartDate`）とカスタムフィールド （`releaseDate`）を組み合わせたものです。

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## 計算フィールドでの数式定数の使用

1. カスタムフォームを開きます。
1. Select計算フィールド。
1. 「**最大化**」をクリックして、計算エディターを開きます。
1. エディターの右側にある「**数式定数**」セクションを見つけます。
1. 数式定数をクリックして式に挿入するか、式エディターに直接参照を入力します。

数式定数参照では、`{DE:fieldName}`構文を使用するカスタムフィールド参照と同様に、`{CONST:constantName}`構文を使用します。

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**例：** DaysUntilRelease数式定数を参照するには、`{CONST:DaysUntilRelease}`と入力します。
>
>数式定数を他の関数、フィールド、演算子と組み合わせることもできます。 例えば、次の式は、リリースまでの日数が30日を超えるかどうかをチェックします。
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

計算フィールドについて詳しくは、[計算フィールドをフォームに追加](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md)を参照してください。

## 数式定数でネイティブフィールドとカスタムフィールドを使用する

計算フィールドは、カスタムフォームのオブジェクトタイプに関連付けられているため、それらのオブジェクトタイプでサポートされているフィールドのみを式で参照できます。 例えば、ネイティブフィールド `{firstName}`は、ユーザーカスタムフォームの計算フィールドでは使用できますが、プロジェクトカスタムフォームでは使用できません。

数式定数は、特定のオブジェクトタイプに関連付けられていません。 1つを定義すると、システム内の任意のネイティブフィールドまたはカスタムフィールドを参照できます。

式で数式定数を使用する場合でも、オブジェクトタイプの制限は引き続き適用されます。 例えば、FullNameという名前の数式定数には、次の式があります。

`CONCAT({firstName}, " ", {lastName})`

この定数は、ユーザーカスタムフォームの計算フィールドで使用できます。 Projectのカスタムフォームでは使用できません。Project オブジェクトの種類は参照フィールドをサポートしていないからです。

数式定数をグローバルに定義しても、オブジェクトタイプの制限は上書きされません。

## ネスト式の定数

数式定数は、他の数式定数を参照できます。 これにより、複雑な計算をより小さく再利用可能な式に分割できます。

>[!INFO]
>
>**例：** ReleaseDurationInWeeks数式定数は、DaysUntilRelease数式定数を参照して、期間を数週間で計算します。
>
>名前：`ReleaseDurationInWeeks`
>
>式：`{CONST:DaysUntilRelease} / 7`

## 数式定数の編集

数式定数を作成した後は、その名前を変更することはできません。 式を更新できます。

数式定数を編集する場合、編集ダイアログには、計算フィールド式で数式定数を参照するカスタムフォームが一覧表示されます。

変更を保存すると、**既存の計算に適用** チェックボックスは、既存の計算フィールド値を更新された式で再計算するかどうかを制御します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">選択済み</td> 
   <td>保存すると、影響を受けるカスタムフォームがアタッチされているすべての既存オブジェクトに対して計算が再計算されます。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">未選択</td> 
   <td>既存の計算フィールドの値は、保存時に変更されません。 後続の計算では、更新された式を使用します。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## 数式定数の制限

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">名前の一意性</td> 
   <td>各数式定数には、一意の名前を付ける必要があります。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">名前の変更</td> 
   <td>定数を作成した後に名前を変更することはできません。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">計算式ごとの定数</td> 
   <td>最大100個。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ネストされた定数深度</td> 
   <td>最大10 レベル。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクトタイプの互換性</td> 
   <td>参照されるすべてのフィールドは、定数を使用するオブジェクトタイプでサポートされている必要があります。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
