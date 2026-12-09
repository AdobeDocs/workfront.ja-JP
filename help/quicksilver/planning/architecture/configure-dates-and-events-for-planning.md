---
title: Adobe Workfront Planningのカスタム四半期の設定
description: システムレベルのカレンダーでカスタム四半期、週、イベントおよび休日を設定して、プランニングタイムラインビューで使用できるようにすることができます。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 11%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Adobe Workfront Planningのカスタム四半期の設定

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">このページでハイライト表示されている情報は、まだ一般に利用できない機能を示します。 すべてのユーザーのプレビュー環境でのみ使用できます。 リリースからプレビューの後、高速リリースを有効にしたお客様は、同じ機能を毎月実稼動環境でも使用できます。</span>

<span class="preview">迅速リリースについて詳しくは、[組織での迅速リリースを有効または無効にする](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。</span>


Workfront管理者は、Adobe Workfront Planningのカスタムイベントカレンダーを作成し、組織のカスタム四半期を設定できます。

会社が購入した商品に応じて、Workfrontの設定領域で次の数の四半期を設定できます。

* Workfrontのみを購入したお客様は、Adobe Workfront システムに最大8つのカスタム四半期を設定できます。

* WorkfrontとWorkfront Planningを購入したお客様は、Workfront システムに対して最大100四半期まで設定できます。この四半期はPlanningでも利用できます。

* WorkfrontとWorkfront Planningを購入されたお客様は、各四半期ごとにカスタム週を設定できます。 カスタム週は、プランニングタイムラインビューに表示されます。

カスタムイベントカレンダーには、次の項目を含めることができます。

* カスタム四半期と週
* <span class="preview">お住まいの地域に関連する祝日</span>
* <span class="preview"> カスタムイベント </span>

これらのイベントを設定すると、組織内の全員が、ビューの設定領域で有効になっている場合は、タイムラインビューでこれらのイベントを表示します。

詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

この機能は、Coworker for Workfrontやその他のMCP ツールでも利用できます。

>[!IMPORTANT]
>
>この記事では、会社がワークフローパッケージに加えてWorkfront計画パッケージを購入した際に、カスタム四半期、週、日付およびイベントを設定する方法について説明します。 ここで説明する機能は、Planning パッケージを含まない別のパッケージとして購入した場合、Workfrontでは使用できません。
>
>組織がPlanning パッケージを購入していない場合のWorkfront Planningのカスタム四半期の設定について詳しくは、[&#x200B; カスタム四半期の有効化](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)を参照してください。


## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] パッケージ</td> 
   <td><p>任意</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] パッケージ</td> 
   <td><p>Workfront パッケージに加えるプランニングパッケージ、またはスタンドアロン製品として購入した場合のプランニングパッケージ</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] ライセンス</td> 
   <td><p>[!UICONTROL Workflow Standard] （ワークフローパッケージを購入した場合）</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] ライセンス</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td>[!UICONTROL System Administrator]</td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## Workfront Planningのカスタム四半期、日付およびイベントの設定

<!--title might change at production??-->

アクセスする環境によって、カスタム四半期、日付およびイベントの設定が異なります。

### 実稼動環境でのWorkfront計画のカスタム四半期の設定

{{step-1-to-setup}}

1. **[!UICONTROL カスタム四半期]**&#x200B;をクリックします。

1. Select **[!UICONTROL カスタム四半期の有効化]**。

1. カスタム四半期の名前を入力します。 例えば、「2021年度第1四半期」とします。
1. カスタム四半期の開始日と終了日を選択します。

1. （オプション）「**」Selectは、新しいカスタム週シーケンス**&#x200B;を開始します。

   このオプションを選択すると、プランニングタイムラインビューで、四半期の最初のカスタム週の開始として、カスタム四半期の開始が設定されます。
1. （オプション）「**カスタム週ラベル形式**」領域で、カスタム週ラベルの&#x200B;**形式**&#x200B;を選択します。 次のオプションから選択します。

   * **W1、W2、W3 ...**。 これはデフォルトの形式です。
   * **FW1、FW2、FW3 ...**
   * **第1週、第2週、第3週、...**
   * **カスタム**

1. （条件付き） **形式** フィールドに&#x200B;**カスタム**&#x200B;を選択した場合は、**カスタムラベル**&#x200B;を入力して、カスタム週を識別します。

   プランニングタイムラインビューにカスタム週が表示されます。

   >[!TIP]
   >
   >カスタムラベルを追加する場合は、最大100文字まで入力できます。
   >
   >最初の週の名前を指定できます。次の週では、同じラベルの後に連続番号を使用します。
   >
   >例えば、「会計週」の&#x200B;**カスタムラベル**&#x200B;は、「会計週1、会計週2、会計週3 ...」のラベルを追加します。 シーケンスの残りの週に送信されます。

1. （オプション）「**[!UICONTROL カスタム四半期を追加]**」をクリックして、システムにカスタム四半期を追加します。

1. （オプションおよび条件付き）Workfront Planningでカスタム四半期および週を表示するには、レコードタイプページに移動してタイムラインビューを開きます。 ビューには、新しいカスタム四半期と週が表示されます。

   >[!TIP]
   >
   >設定した場合は、ページを更新する必要がある場合があります。


   詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

   >[!IMPORTANT]
   >
   > 四半期の間にギャップまたは重複がある場合は、カスタム四半期を保存できません。
   >![重複警告を含むカスタム四半期](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. （オプション）レコードタイプページに移動し、タイムラインビューを開きます。 ビューには、新しいカスタム四半期が表示されます。

   詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

   Workfrontでのカスタム四半期の表示について詳しくは、[&#x200B; カスタム四半期の有効化](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)を参照してください。

<div class="preview">

### プレビュー環境でのWorkfront計画のカスタム四半期の設定

カスタム四半期と週に加えて、カスタムイベントと休日をプランニングタイムラインビューに追加できます。

{{step-1-to-setup}}

1. **[!UICONTROL 日付とイベント]**&#x200B;をクリックします。
1. 次のいずれかをクリックし、次のセクションの手順に従います。

   * [カスタム四半期](#configure-custom-quarters)
   * [地域の祝日](#configure-regional-holidays)
   * [カスタムイベント](#configure-custom-events)

#### カスタム四半期の設定

1. 前述のように&#x200B;**日付とイベント**&#x200B;の設定を開始し、**カスタム四半期**&#x200B;をクリックします。

   ![計画用のカスタム四半期](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. カスタム四半期の名前を入力します。 例えば、「2021年度第1四半期」とします。
1. カスタム四半期の開始日と終了日を選択します。

1. （オプション）「**」Selectは、新しいカスタム週シーケンス**&#x200B;を開始します。

   このオプションを選択すると、プランニングタイムラインビューで、四半期の最初のカスタム週の開始として、カスタム四半期の開始が設定されます。
1. （オプション）「**カスタム週ラベル形式**」領域で、カスタム週ラベルの&#x200B;**形式**&#x200B;を選択します。 次のオプションから選択します。

   * **W1、W2、W3 ...**。 これはデフォルトの形式です。
   * **FW1、FW2、FW3 ...**
   * **第1週、第2週、第3週、...**
   * **カスタム**

1. （条件付き） **形式** フィールドに&#x200B;**カスタム**&#x200B;を選択した場合は、**カスタムラベル**&#x200B;を入力して、カスタム週を識別します。

   プランニングタイムラインビューにカスタム週が表示されます。

   >[!TIP]
   >
   >カスタムラベルを追加する場合は、最大100文字まで入力できます。
   >
   >最初の週の名前を指定できます。次の週では、同じラベルの後に連続番号を使用します。
   >
   >例えば、「会計週」の&#x200B;**カスタムラベル**&#x200B;は、「会計週1、会計週2、会計週3 ...」のラベルを追加します。 シーケンスの残りの週に送信されます。

1. （オプション）「**[!UICONTROL カスタム四半期を追加]**」をクリックして、システムにカスタム四半期を追加します。

   >[!IMPORTANT]
   >
   > 会社が[!DNL Workfront Planning]を購入した場合、四半期の間にギャップまたは重複がある場合は、カスタム四半期を保存できません。
   >![重複の警告があるカスタム四半期](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >四半期間のギャップと重複は、[!DNL Workfront]人のお客様に対してのみ許可されます。

1. （オプションおよび条件付き）Workfront Planningでカスタム四半期および週を表示するには、レコードタイプページに移動してタイムラインビューを開きます。 ビューには、新しいカスタム四半期と週が表示されます。

   詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

   Workfrontでのカスタム四半期の表示について詳しくは、[&#x200B; カスタム四半期の有効化](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)を参照してください。


#### 地域の祝日の設定

1. 上記のように&#x200B;**日付とイベント**&#x200B;の設定を開始し、**地域の祝日**&#x200B;をクリックします。

   ![&#x200B; セットアップの祝日](assets/regional-holidays-in-setup.png)

1. 「**未選択のカレンダー**」検索ボックスに国の名前を入力し、「+」アイコンをクリックして「**選択したカレンダー**」リストに追加するか、カレンダーに追加する個々の休日を選択します。

   右側のカレンダープレビューでは、選択したカレンダーまたは休日に関連付けられた休日が表示されます。

   Workfrontは使用可能なカレンダーを設定し、編集できません。
1. （オプション）選択したカレンダーのいずれかを展開し、含めない休日の選択を解除します。

   カレンダーは自動的に保存されます。

1. **メインメニュー** > **計画** > ワークスペース > レコードタイプ > タイムラインビューに移動して、タイムラインビューの上部に「**休日とイベント**」セクションを表示します。 ビューの&#x200B;**設定**&#x200B;でこのセクションを表示するには、選択する必要があります。

   詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

#### カスタムイベントの設定

1. 前述のように&#x200B;**日付とイベント**&#x200B;の設定を開始し、**カスタムイベント**&#x200B;をクリックします。

   セットアップの![&#x200B; カスタムイベント &#x200B;](assets/custom-events-in-setup.png)

1. 次のいずれかの操作を行います。

   * デフォルトの&#x200B;**カスタムイベント** カレンダーでイベントの名前を入力し、**開始日**&#x200B;と&#x200B;**終了日**&#x200B;を追加します。

     >[!TIP]
     >
     >カスタムイベントカレンダーはデフォルトで使用できますが、管理者は名前を変更できます。
   * **ドロップダウンメニュー**&#x200B;から、別のカレンダーを選択するか、**新しいイベントカレンダー**&#x200B;をクリックして1つを作成します。 **名前**&#x200B;を追加し、**作成**&#x200B;をクリックします。
   * 「**ファイルをアップロード**」をクリックして、イベントを含むCSV、Excel、またはiCalendar （.ics）ファイルを追加します。
   * カレンダーの日をダブルクリックして、**新しいイベント** ボックスを開き、カスタムイベントを追加し、**名前**、**イベントカレンダー**、**色**、**開始日**、**終了日**&#x200B;を選択して保存します。

   右側のカレンダープレビューで、選択したカレンダーのイベントが表示されます。

   カレンダーは自動的に保存されます。
1. （オプション）カレンダーからイベントを削除するには、カレンダーの左側にあるリストのイベント名にカーソルを合わせ、**詳細** > **削除**&#x200B;をクリックします。 イベントは直ちにカレンダーから削除され、復元できません。

1. **メインメニュー** > **計画** > ワークスペース > レコードタイプ > タイムラインビューに移動して、タイムラインビューの上部に「**休日とイベント**」セクションを表示します。 ビューの&#x200B;**設定**&#x200B;でこのセクションを表示するには、選択する必要があります。

   詳しくは、[タイムラインビューの管理](/help/quicksilver/planning/views/manage-the-timeline-view.md)を参照してください。

</div>
