---
content-type: overview;how-to-procedural
product-area: projects
keywords: 分析，指標，プロジェクト，タスク，担当者，完了，ステータス，期限切れ，今後の予定
navigation-topic: manage-projects
title: プロジェクト指標の理解
description: プロジェクト指標を使用すると、プロジェクトで発生していることをビジュアライゼーションで表示し、プロジェクトのニーズやステータスをすばやく評価できます。 プロジェクトの左側のパネルにある指標領域の解釈方法を説明します。
author: Alina
feature: Work Management
exl-id: 54c2a59d-9f6b-4126-9526-5169aeda8517
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/ebZ7z4dnpQUN0i0zbEuyqx0tZBbDfTJWgqw743E2a2U
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc4a98977aa187128daed5091bce6982d5978c32
workflow-type: tm+mt
source-wordcount: '1248'
ht-degree: 83%
---
# プロジェクト指標について

プロジェクト指標を使用すると、プロジェクトのパフォーマンスに関する概要をグラフ形式で表示できます。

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
   <td> <p>明るいまたはそれ以上</p>
   <p>レビュー以上</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>プロジェクトへの表示アクセス</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> <p>プロジェクトに対する権限の表示</p> </td> 
  </tr> 
 </tbody> 
</table>

*詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Workfront license*</td> 
   <td> <p>New: Light or higher </p>
   <p>Current: Review or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 前提条件

プロジェクトの左側のパネルから指標領域にアクセスするには、次の操作を行う必要があります。

* レイアウトテンプレートのプロジェクト領域で、左側のパネルの「指標」オプションを有効にします。

  Workfront の管理者またはグループ管理者がレイアウトテンプレートを使用して左側のパネルをカスタマイズする方法について詳しくは、[レイアウトテンプレートを使用した左側のパネルのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)を参照してください。

## プロジェクトの指標領域の概要

プロジェクト指標を使用すると、プロジェクトで発生していることをビジュアライゼーションで表示し、プロジェクトのニーズやステータスをすばやく評価できます。

![&#x200B; プロジェクト指標](assets/project-metrics-full-screen-350x238.png)

指標領域では、プロジェクト全体の健全性のほか、次の情報を確認できます。

* 作業がアクティブまたは停止している場所
* 割り当てられた作業項目を開いたユーザー
* 予定完了日を超過した、または予定完了日に近いタスクやイシューの詳細

完了したタスク、未完了タスク、期限切れのタスク、タスク棒グラフ、ドーナツチャート、担当者棒グラフ、およびリストをクリックすると開きます。

<!--old: You can also drill in to each chart to look more closely at tasks or issues in a specific category.-->

これらのタスクやイシューの確認について詳しくは、[指標の詳細を表示](#view-metrics-details)を参照してください。

<!--
this was deprecated: 
>[!TIP]
>
>To see metrics at a higher level for a group of projects within a program, portfolio, etc., navigate to the Enhanced analytics area.  
>To learn more about Enhanced analytics, see [Enhanced analytics overview](../../../enhanced-analytics/enhanced-analytics-overview.md).
-->

## プロジェクトの KPI

主要業績評価指標（KPI）は、指標領域の上部に表示されます。

![&#x200B; プロジェクト指標](assets/project-metrics-kpis-350x52.png)

これらの KPI は、次のカテゴリに分類されます。

| KPI カテゴリ | 定義 |
|---|---|
| 完了タスク | **完了タスク**&#x200B;には、完了ステータスのタスクの数が表示されます。 この数値には、「完了」と同等のカスタムステータスを持つタスクも含まれます。 |
| 未完了タスク | **未完了タスク**&#x200B;には、「完了」ステータス、「クローズ」ステータス、または「完了」と同等のステータスではないタスクの数が表示されます。 |
| 期限切れタスク | **期限切れタスク**&#x200B;には、予定完了日を超過しており、「完了」ステータス、「クローズ」ステータス、「完了」または「クローズ」と同等のステータスではないタスクの数が表示されます。 |
| 合計タスク数 | **合計タスク**&#x200B;は、サブタスクのないプロジェクト内のタスクの数を示します。 親タスクはカウントされません。<!--old: shows the total number of tasks in the project--> |

>[!TIP]
>
>特定の KPI の作業項目リストを表示するには、その KPI をクリックします。 このリストでは、特定の作業アイテムをクリックして、新規タブに詳細を表示できます。\
>![完了したタスク &#x200B;](assets/completed-tasks-dialog-350x75.png)\
>詳しくは、[指標の詳細を表示](#view-metrics-details)を参照してください。

## タスクまたはイシューの棒グラフ

プロジェクト KPI の下に表示される棒グラフで、プロジェクト内の作業項目のステータスや優先度を確認できます。 タスクビューはデフォルトで選択されています。

このグラフでステータスを選択すると、プロジェクトのタスクまたはイシューのステータスをすべて表示できます。 各ステータスは、グラフの棒でグループ化されます。 このグラフには、すべてのデフォルトのシステムステータスとカスタムステータスが表示されます。

![&#x200B; ステータス別タスクの問題](assets/project-metrics-task-issue-by-status-350x120.png)

このグラフで優先度を選択すると、プロジェクトのタスクまたはイシューの優先度をすべて表示できます。

![&#x200B; タスクとイシュー（優先度別） &#x200B;](assets/project-metrics-task-issue-by-priority-350x121.png)

>[!TIP]
>
>特定のステータスまたは優先度を持つ作業項目のリストを表示するには、グラフの棒をクリックします。 このリストでは、特定の作業アイテムをクリックして、新規タブに詳細を表示できます。\
>![完了したタスク ボックス &#x200B;](assets/completed-tasks-dialog-350x75.png)\
>詳しくは、[指標の詳細を表示](#view-metrics-details)を参照してください。

## ドーナツグラフ

プロジェクト KPI の下にあるドーナツグラフを使用すると、プロジェクト内の完了作業アイテムと未完了作業アイテムの比率を確認できます。

![完了状況別のタスクまたは問題](assets/tasks-issues-by-complete-status-350x250.png)

グラフの上にあるドロップダウンメニューで、次のオブジェクトを選択できます。

| オブジェクト | 説明 |
|---|---|
| すべてのタスク | **タスク**&#x200B;を選択すると、サブタスク <!--old: shows you the total number of tasks in the project-->を持たないプロジェクト内のタスクの数と、完了タスクと未完了タスクの比率が表示されます。 親タスクはカウントされません。 |
| すべてのイシュー | 「**イシュー**」を選択すると、プロジェクト内のイシューの合計数と、完了したイシューと未完了のイシューの比率が表示されます。 |

>[!TIP]
>
>完了または未完了な作業アイテムのリストを表示するには、ドーナツグラフで該当するセクションをクリックします。 このリストでは、特定の作業アイテムをクリックして、新規タブに詳細を表示できます。\
>![完了したタスク ボックス &#x200B;](assets/completed-tasks-dialog-350x75.png)\
>詳しくは、[指標の詳細の表示](#view-metrics-details)を参照してください。

## 担当者の棒グラフ

担当者の棒グラフには、プロジェクト内の各ユーザーに割り当てられたタスクの数が表示されます。 この数は、ドロップダウンメニューから選択したカテゴリによって異なります。

![担当者によるタスクと問題](assets/tasks-issues-by-assignee-350x104.png)

次のカテゴリでプロジェクトのタスク割り当てを確認することを選択できます。

| 完了 | 「**完了**」を選択すると、各ユーザーに割り当てられたタスクの完了した数が表示されます。 |
|---|---|
| 未完了 | 「**未完了**」を選択すると、各ユーザーに割り当てられている、まだ完了していないタスクの数が表示されます。 |
| 予定 | 「**予定**」を選択すると、各ユーザーに割り当てられている、予定開始日にまだ達していないタスクの数が表示されます。 |
| 期限切れ | 「**期限切れ**」を選択すると、各ユーザーに割り当てられている、予定完了日を過ぎていて、まだ完了していないタスクの数が表示されます。 |

>[!TIP]
>
>選択したカテゴリで特定のユーザーに割り当てられている作業アイテムのリストを表示するには、グラフでユーザー名の横にあるバーをクリックします。 このリストでは、特定の作業アイテムをクリックして、新規タブに詳細を表示できます。\
>![完了したタスク ボックス &#x200B;](assets/completed-tasks-dialog-350x75.png)\
>詳しくは、[指標の詳細の表示](#view-metrics-details)を参照してください。

## 指標の詳細の表示 {#view-metrics-details}

指標エリアでグラフを操作して、グラフの様々な側面を確認したり、グラフ内のタスクやイシューをより詳細に調べたりできます。

1. 指標を表示するプロジェクトに移動します。
1. 左側のパネルで、**指標**&#x200B;をクリックします。\
   指標エリアのグラフには、デフォルトでタスクの情報が表示されます。\
   ![指標セクション &#x200B;](assets/metrics-section-350x298.png)

1. （条件付き）グラフにドロップダウン矢印が表示される場合は、グラフの&#x200B;**ドロップダウン矢印** アイコン ![&#x200B; ドロップダウン矢印](assets/dropdown-arrow.png)をクリックし、メニューから必要なオプションを選択します。\
   各グラフのメニューに表示されるオプションについて詳しくは、上記の関連する節を参照してください。

1. （オプション）ページ上の指標のタスクやイシューを詳しく調べるには、以下の手順を実行します。

   1. 詳細を表示する要素（特定のユーザーに割り当てられたタスク、優先度の高いイシュー、すべての期限切れのタスクなど）をクリックします。

      タスクまたはイシューのリストが表示されます。

      ![完了したタスク ボックス &#x200B;](assets/completed-tasks-dialog-350x75.png)

   1. リストの下部にある矢印を使用して、確認するタスクまたはイシューを見つけます。

      または

      特定のページにタスクやイシューを表示するには、特定の数を選択します。

      ![Pagination](assets/pagination-300x152.png)

   1. さらに詳細を表示するには、タスクまたはイシューを選択します。

      タスクまたはイシューが新規タブで開きます。

1. （オプション）プロジェクト指標ダッシュボードを.png ファイルに書き出すには、**書き出し** アイコン ![書き出しアイコン &#x200B;](assets/export.png)をクリックし、ドロップダウンメニューから「**PNGとして書き出し**」を選択します。

   >[!TIP]
   >
   >ダッシュボードを書き出すと、書き出されたファイルには、現在ビューポートに表示されている内容のみが含まれます。 書き出されたファイルに特定の要素を含めるには、ページ上を上下にスクロールするか、ブラウザーのズーム設定を調整する必要が生じる場合があります。
