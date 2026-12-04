---
product-area: Canvas Dashboards
navigation-topic: report-types
title: キャンバスダッシュボードでの KPI レポートの作成
description: 単一の集計されたKPIを目立つように表示するKPI レポートをCanvas ダッシュボードに追加できます。
author: Courtney
feature: Reports and Dashboards
exl-id: e1c68ac3-112e-4f9e-b644-f44bb0778b92
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/5tFfjJfCZzD-xA4YgFpz9V3jIVG2etiYJ-KAwPLI-Sk
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 94d3b68729b0fec6c53a30a478a9177f5f813a3e
workflow-type: tm+mt
source-wordcount: '1425'
ht-degree: 10%
---
# キャンバスダッシュボードでの KPI レポートの作成

{{highlighted-preview}}

>[!IMPORTANT]
>
>Canvas ダッシュボード機能は現在、ベータ版ステージに参加しているユーザーのみが利用できます。 機能の一部が完了していないか、この段階で意図したとおりに動作しない可能性があります。 ご利用のエクスペリエンスに関するフィードバックは、Canvas ダッシュボードのベータ版の概要記事の「[&#x200B; フィードバックを提供](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback)」セクションの手順に従って送信してください。<br>
>バグや技術的な問題についてフィードバックがある場合は、Workfront サポートにチケットを送信してください。 詳しくは、[&#x200B; カスタマーサポートにお問い合わせください](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>を参照してください


主要業績評価指標データを数値として視覚的に表すKPI レポートを作成してCanvas ダッシュボードに追加し、それを使用してプロジェクトやチームのパフォーマンスを確認できます。

![KPI レポートの例](assets/kpi-example-main.png)

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront パッケージ</p></td> 
   <td> 
<p>任意 </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td> 
<p>標準</p> 
<p>プラン</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>アクセスレベル設定</p></td> 
   <td><p>レポート、ダッシュボードおよびカレンダーへのアクセスを編集する</p>
  </td> 
  </tr>  
</tbody> 
</table>

この表の情報について詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。
+++

## 前提条件

KPI レポートを作成する前に、ダッシュボードを作成する必要があります。 詳しくは、[&#x200B; キャンバスダッシュボードの作成](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md)を参照してください。

## キャンバスダッシュボードでの KPI レポートの作成

KPI レポートを作成するには、多くの設定オプションを使用できます。 このセクションでは、のものを作成する一般的なプロセスについて説明します。

{{step1-to-dashboards}}

1. 左側のパネルで、**Canvas Dashboards**&#x200B;をクリックし、レポートを追加するダッシュボードの名前をクリックします。

1. ページの右上隅にある「**レポートを追加**」をクリックします。

1. 「**レポートを追加**」ボックスで、「**レポートを作成**」を選択します。

1. 左側で、**KPI**&#x200B;を選択します。

1. 右上隅の「**レポートを作成**」をクリックします。

1. 次の手順に従って、**Details** セクションを設定します。

   1. レポート **の名前**&#x200B;を入力してください。
   1. レポート **説明**&#x200B;を入力します。

      >[!NOTE]
      >
      >説明は、KPI値の下のキャプションとして使用されます。 説明を入力しない場合は、次の手順で選択した集計と集計タイプに基づいて、キャプションが生成されます。

   1. （オプション）「**アクセス権**」フィールドでこのレポートを実行し、レポートを使用する権限を持つユーザーの名前を入力し始め、リストに表示されるユーザーを選択します。 レポートを別のユーザーとして実行するように設定すると、ダッシュボードのすべてのビューアに、自分のアクセスレベルに関係なく、同じデータが表示されます。 ユーザーを選択しない場合、各ビューアには自分の権限に基づくデータが表示されます。

      >[!IMPORTANT]
      >
      >選択したユーザーが非アクティブ化されるか、関連するワークスペースまたはレコードタイプへのアクセス権を失った場合、レポートに不完全なデータが表示されるか、レンダリングに失敗する可能性があります。

1. 以下の手順に従って、**ビルド KPI** セクションを設定します。

   1. 左側のパネルで、**KPIの作成** ![KPIの作成アイコン &#x200B;](assets/build-kpi-icon.png) アイコンをクリックします。

   1. **Select フィールド**&#x200B;をクリックし、レポートに追加するフィールドを指定します。

   1. 「**集計タイプ**」ドロップダウンで、データのロールアップ方法を選択してKPI出力を生成します。 このフィールドのオプションは、前の手順で選択したフィールドのタイプによって異なります。

1. 左側のパネルで、**フィルター** ![&#x200B; フィルターアイコン &#x200B;](assets/filter-icon.png) アイコンをクリックし、表示されるデータを決定する条件を設定します。

   詳しくは、「[&#x200B; キャンバスダッシュボードでレポートをフィルタリング &#x200B;](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md)」を参照してください。

1. 「**ドリルダウン列設定**」セクションを設定するには、次の手順に従います。

   1. 左側のパネルで、**ドリルダウン列** ![&#x200B; ドリルダウン列アイコン &#x200B;](assets/drilldown-column.png) アイコンをクリックします。 グラフのフィールドは、右側のプレビューセクションに列として自動的に表示されます。

   1. （オプション）既存の列設定のいずれかを更新するには、**現在の列** セクションで更新する列を選択し、目的の情報（ラベル、リンクされたステータス、書式設定ルールなど）を更新します。

   1. **列を追加**&#x200B;をクリックし、テーブルに列として表示するフィールドを選択します。 追加する各列について、このプロセスを繰り返します。

   1. <span class="preview">既定の並べ替えオプションの設定：</span>

      1. <span class="preview">列の並べ替えを有効にするには、**列** タブで、**並べ替え** ![並べ替えアイコン &#x200B;](assets/add-sort-icon.png) アイコンをクリックします。</span>
      1. <span class="preview">昇順または降順をデフォルトとして設定するには、ページの上部にある「**並べ替え**」タブをクリックし、次に、目的の列の横にある「**昇順** ![昇順アイコン &#x200B;](assets/ascending-icon.png)」または「**降順** ![降順アイコン &#x200B;](assets/descending-icon.png)」ソートアイコンをクリックします。 テーブルのプレビューが更新され、新しい並べ替え順序が反映されます。</span>
      1. <span class="preview">列で並べ替える機能を削除するには、ページの上部にある「**並べ替え**」タブをクリックし、目的の列の横にある「**削除** ![昇順アイコン &#x200B;](assets/delete.png)」をクリックします。 テーブルのプレビューが更新され、新しい並べ替え順序が反映されます。</span>

1. 左側のパネルで、**ドリルダウン グループ設定** ![&#x200B; ドリルダウン グループ アイコン &#x200B;](assets/drilldown-group-icon.png) アイコンをクリックし、ドリルダウン テーブルのグループ化を追加します。

   詳しくは、[&#x200B; カンバスダッシュボードでのレポートデータのグループ化](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md)の「[&#x200B; グラフおよびKPI レポートでのドリルダウングループ化の設定](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports)」を参照してください。

1. **保存**&#x200B;をクリックしてレポートを作成し、ダッシュボードに追加します。

## KPI レポートの作成例

ここでは、保留中のドキュメントの承認を表示するKPI レポートを作成する手順について説明します。

KPI レポートの例について詳しくは、[&#x200B; レビューと承認用のレポートダッシュボードの作成](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md)を参照してください。

{{step1-to-dashboards}}

1. 左側のパネルで、**Canvas Dashboards**&#x200B;をクリックし、レポートを追加するダッシュボードの名前をクリックします。

1. ページの右上隅にある「**レポートを追加**」をクリックします。

1. 「**レポートを追加**」ボックスで、「**レポートを作成**」を選択します。

1. 左側で、**KPI**&#x200B;を選択します。

1. 右上隅の「**レポートを作成**」をクリックします。

1. 次の手順に従って、**Details** セクションを設定します。

   1. 「**名前**」フィールドに「*保留中*」と入力します。
   1. 「**説明**」フィールドに「*承認待ち*」と入力します。 KPI値の下にキャプションとして表示されます。

1. 以下の手順に従って、**ビルド KPI** セクションを設定します。

   1. 左側のパネルで、**KPIの作成** ![KPIの作成アイコン &#x200B;](assets/build-kpi-icon.png)をクリックします。

   1. **Select フィールド**&#x200B;をクリックします。

   1. **ドキュメント承認** フォルダーを探して選択します。

   1. Select **ステータス**。

   1. 「**集計タイプ**」ドロップダウンで、「**カウント**」を選択します。

1. 次の手順に従って、**Filter** セクションを設定します。

   1. 左側のパネルで、**フィルター** ![&#x200B; フィルターアイコン &#x200B;](assets/filter-icon.png) アイコンをクリックします。

   1. Select **フィルターを編集**。

   1. 「**条件を追加**」をクリックします。

   1. 空の条件フィルターをクリックし、**フィールドを選択**&#x200B;をクリックしてから、**ステータス**&#x200B;を選択します。
   1. 演算子を&#x200B;**次と等しい**&#x200B;のままにし、テキストボックスに「_保留中のレビュー_」と入力します。
      ![保留中のkpi フィルターの例](assets/pending-kpi-filter.png)
1. 画面の右上隅にある「**保存**」をクリックします。

## KPI レポートを作成する際の考慮事項

### 財務データを使用したレポート

アクセスレベルで財務データへの表示または編集アクセス権を持つユーザーは、タスクまたはプロジェクトレベルで「財務を表示」権限が削除された場合でも、Canvas ダッシュボードのビジュアライゼーションに財務データが表示されます。

* アクセスレベルでの財務データへの権限を持っていないユーザーの場合、レポートに財務データは表示されません。
* 財務データを表示できるユーザーの場合、既に表示権限を持っているレコード（プロジェクト、タスク、イシューなど）のみが表示されます。 アクセスできないレコードの財務数値は表示されません。
* レポート作成者は、ダッシュボードに財務データを含める際には注意を払い、ダッシュボードを誰と共有するかを慎重に検討し、意図しないアクセスを防ぐ必要があります。

これは既知の制限であり、今後も対処する予定です。

### フィールドセレクターの活用

「**KPIを作成**」セクションの&#x200B;**セクション** ドロップダウンは、フィールドセレクターの選択肢を絞り込んで、テーブルレポートの作成時にオブジェクトを見つけやすくするように設計されています。 まず、基本エンティティオブジェクトを選択します。

* **すべてのセクション**: WorkfrontおよびWorkfront Planningのすべてのオブジェクトタイプ。
* **Workfront オブジェクト**：ネイティブ Workfront オブジェクト。
* **プランニングレコードタイプ**: Workfront Planningで定義されたカスタムレコードタイプ。

![&#x200B; セクション ドロップダウン &#x200B;](assets/sections-dropdown.png)

基本エンティティオブジェクトを選択すると、**セクション** ドロップダウンが更新され、選択できるフィールドタイプオプションが表示されます。

* **すべてのセクション**：ネイティブフィールド、カスタムフィールド、関連オブジェクト。
* **すべてのフィールド**：ネイティブフィールドとカスタムフィールドの両方（関係は除く）。
* **カスタムフィールド**：カスタムフォームまたはプランニングレコードの顧客定義フィールド。
* **Workfront フィールド**：ネイティブフィールドのみ。
* **関係**：接続レコード。

![&#x200B; レポート可能なオブジェクトの選択](assets/reportable-objects-selection.png)

### 子オブジェクトの参照

その他の列、フィルターオプション、グループ化属性に対して使用できるリレーションシップは、通常、Workfront オブジェクト階層内の上位のオブジェクトに限定されるか、レポートの基本エンティティオブジェクトに対して1つの選択範囲が設定されます。 これには、次のような例外があります。

* プロジェクト/タスク
* ドキュメント承認/ドキュメント承認ステージ
* ドキュメント承認ステージ/ドキュメント承認ステージ参加者

上記の親子関係のいずれかを使用すると、親オブジェクトに接続されている各子レコードのテーブルに行が表示されます。


