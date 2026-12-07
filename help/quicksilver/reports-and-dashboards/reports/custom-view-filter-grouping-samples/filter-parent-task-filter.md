---
content-type: reference
product-area: reporting;projects
navigation-topic: custom-view-filter-and-grouping-samples
title: フィルター：親タスクを表示
description: 以下のタスクフィルターを適用して、作業タスクを表示できます。 作業タスクとは、独立して作業でき、他のタスクの親タスクではないタスクです。 ある例では、フィルターは、親自身になり得る子タスクを識別します。 この場合、それらは作業タスクではありません。
author: Lisa and Courtney
feature: Reports and Dashboards
exl-id: 4c3956e1-59e0-4bf2-8739-8064271d6281
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/1hGzzefwLdDl3rU0A-O3JZVHOdhO8nmHxd38Fs0o6Yg'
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
source-wordcount: '833'
ht-degree: 63%
---
# フィルター：親タスクを表示

<!--Audited: 10/2024-->

以下のタスクフィルターを適用して、作業タスクを表示できます。 作業タスクとは、独立して作業でき、他のタスクの親タスクではないタスクです。 ある例では、フィルターは、親自身になり得る子タスクを識別します。 この場合、それらは作業タスクではありません。

>[!TIP]
>
>* 1 つのレポートに複数のフィルターを追加する場合は、すべてのフィルターを Report Builder インターフェイスを使用して追加し、他のフィルタールールをすべて追加した後で「テキストモードに切り替え」をクリックすることをお勧めします。 次に、上記のように、親タスクフィルターのコードを追加できます。 
>* また、レポートを読みやすくするために、プロジェクト名のグループ化を追加することをお勧めします。 レポートへのグループ化の追加について詳しくは、[Adobe Workfront でのグループ化の概要](../../../reports-and-dashboards/reports/reporting-elements/groupings-overview.md)の記事を参照してください。
>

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
   <p>コントリビューターまたはフィルターを変更するリクエスト </p>
   <p>レポートを修正する標準または計画</p>
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>レポート、ダッシュボード、カレンダーへのアクセス権を編集して、レポートを変更できるようにします。</p> <p>フィルターを変更する場合は、フィルター、ビュー、グループ化への編集アクセス権</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> <p>レポートに対する権限を管理します。</p>  </td> 
  </tr> 
 </tbody> 
</table>

この表の情報について詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 子のないタスクを表示します（親を含む可能性があります）

次のフィルターをタスクレポートに適用して、子のないタスクを表示できます。 彼らは自分の両親を持ち、他の仕事の子供になることができます。

1. 右上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューアイコン &#x200B;](assets/main-menu-icon.png)、または左上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューライン &#x200B;](assets/lines-main-menu.png)から、使用可能な場合は、**レポート**&#x200B;をクリックします。

1. 「**新しいレポート**」をクリックします。
1. 「**タスクレポート**」を選択します。
1. 「**フィルター**」をクリックします。
1. 「**フィルタールールを追加**」をクリックします。
1. **フィールド名の入力を開始…**&#x200B;行で、**子の数**&#x200B;を入力し始め、リストに表示されたら&#x200B;**タスク >>子の数**&#x200B;をクリックします。

1. 修飾子として「**等しい（大文字と小文字を区別）**」を選択し、子の数に **0** と入力します。\
   ![親タスクフィルター](assets/parent-task-filter-from-the-ui-350x76.png)

   または

   「**テキストモードに切り替え**」をクリックし、テキスト編集ウィンドウで、次のテキストをコピーして貼り付けます

   ```
   numberOfChildren=0
   numberOfChildren_Mod=eq
   ```


1. 「**保存して閉じる**」をクリックします。

   これにより、システム内で動作しているすべてのタスクのレポートが取得されます。 これらのタスクの一部は親を持つことができますが、親タスク自体ではありません。

## 親を含むタスクを表示（子を含む可能性があります）

次のフィルターをタスクレポートに適用して、親を持つタスク、つまり子タスクを表示できます。 ただし、フィルターによって子が除外されないので、これらのタスクには、独自の子を含めることもできます。 他のタスクの親でもある子タスクは、作業タスクとは見なされません。

1. 右上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューアイコン &#x200B;](assets/main-menu-icon.png)、または左上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューライン &#x200B;](assets/lines-main-menu.png)から、使用可能な場合は、**レポート**&#x200B;をクリックします。

1. 「**新しいレポート**」をクリックします。
1. 「**タスクレポート**」を選択します。
1. 「**フィルター**」をクリックします。
1. 「**フィルタールールを追加**」をクリックします。
1. **フィールド名の入力を開始…**&#x200B;行で、**親ID**&#x200B;の入力を開始し、リストに表示されたら&#x200B;**タスク >>親ID**&#x200B;を選択します。
1. 修飾子に「**空白でない**」を選択します。

   ![親IDが空白ではありません](assets/filter-parent-id-not-blank-350x100.png)

   または

   「**テキストモードに切り替え**」をクリックし、テキスト編集ウィンドウで次のテキストをコピーして貼り付けます。 

   `parentID_Mod=notblank`

1. 「**保存して閉じる**」をクリックします。

   これにより、親を持ち、その親の子タスクであるシステム内のすべてのタスクのレポートが取得されます。 これらのタスクの一部は、親自身である可能性があります。

## 子を持たず、親を持たないタスクを表示する（スタンドアロンタスク）

次のフィルターをタスクレポートに適用して、スタンドアロンの作業タスクを表示できます。 これらのタスクには親がなく、自分の子どもはいません。

1. 右上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューアイコン &#x200B;](assets/main-menu-icon.png)、または左上隅の&#x200B;**メインメニュー** ![&#x200B; メインメニューライン &#x200B;](assets/lines-main-menu.png)から、使用可能な場合は、**レポート**&#x200B;をクリックします。

1. 「**新しいレポート**」をクリックします。
1. 「**タスクレポート**」を選択します。
1. 「**フィルター**」をクリックします。
1. 「**フィルタールールを追加**」をクリックします。
1. **フィールド名の入力を開始…**&#x200B;行で&#x200B;**子の数**&#x200B;を入力し始め、リストから&#x200B;**タスク >>子の数**&#x200B;を選択します。
1. 修飾子として「**等しい（大文字と小文字を区別）**」を選択し、子の数に **0** と入力します。
1. 「**別のフィルタールールを追加**」をクリックします。
1. **フィールド名の入力を開始…**&#x200B;行で&#x200B;**親ID**&#x200B;の入力を開始し、リストから&#x200B;**タスク >>親ID**&#x200B;を選択します。
1. 修飾子のSelect **は空白**&#x200B;です。

   ![親IDが空白で子がありません](assets/filter-parent-id-blank-and-zero-children-350x121.png)

   または

   手順6 ～ 10 <!--ensure steps above stay accurate-->の代わりに、**テキストモードに切り替え**&#x200B;をクリックし、テキスト編集ウィンドウで、次のテキストをコピーして貼り付けます。

   ```
   numberOfChildren=0
   numberOfChildren_Mod=eq
   parentID_Mod=isblank
   ```

1. 「**保存して閉じる**」をクリックします。

   これにより、親も子も含まないシステム内のすべてのタスクのレポートが取り込まれます。 これらは、スタンドアロンの作業タスクです。
