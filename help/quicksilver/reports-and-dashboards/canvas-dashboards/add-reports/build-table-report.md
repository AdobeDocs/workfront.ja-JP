---
product-area: Canvas Dashboards
navigation-topic: report-types
title: キャンバスダッシュボードでのテーブルレポートの作成
description: カンバスダッシュボードにテーブルレポートを追加すると、データを表形式で視覚化できます。
author: Courtney
feature: Reports and Dashboards
exl-id: a7aa8614-6e80-4fc1-88ff-d952d87ddcbc
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/Xcq8aeqqH-JPYtfmbcf1gld93O6N93O9j0wqohss7oQ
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
source-wordcount: '1290'
ht-degree: 11%
---
# キャンバスダッシュボードでのテーブルレポートの作成

{{highlighted-preview}}

>[!IMPORTANT]
>
>Canvas ダッシュボード機能は現在、ベータ版ステージに参加しているユーザーのみが利用できます。 機能の一部が完了していないか、この段階で意図したとおりに動作しない可能性があります。 ご利用のエクスペリエンスに関するフィードバックは、Canvas ダッシュボードのベータ版の概要記事の「[&#x200B; フィードバックを提供](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback)」セクションの手順に従って送信してください。<br>
>バグや技術的な問題についてフィードバックがある場合は、Workfront サポートにチケットを送信してください。 詳しくは、[&#x200B; カスタマーサポートにお問い合わせください](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md).<br>を参照してください


カンバスダッシュボードにテーブルレポートを追加すると、データを表形式で視覚化できます。

![表レポートの例](assets/table-example-main.png)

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
<p>標準 </p> 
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

表レポートを作成する前に、ダッシュボードを作成する必要があります。 詳しくは、[&#x200B; キャンバスダッシュボードの作成](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md)を参照してください。


## キャンバスダッシュボードでのテーブルレポートの作成

テーブルレポートを作成するには、多くの設定オプションを使用できます。 このセクションでは、のものを作成する一般的なプロセスについて説明します。

{{step1-to-dashboards}}

1. 左側のパネルで、**Canvas Dashboards**&#x200B;をクリックし、レポートを追加するダッシュボードの名前をクリックします。

1. ページの右上隅にある「**レポートを追加**」をクリックします。

1. 「**レポートを追加**」ボックスで、「**レポートを作成**」を選択します。

1. 左側で、**テーブル**&#x200B;を選択します。

1. 右上隅の「**レポートを作成**」をクリックします。

1. （オプション）次の手順に従って、**詳細** セクションを設定します。

   1. レポート **の名前**&#x200B;を入力してください。

   1. レポート **説明**&#x200B;を入力します。

   1. （オプション）「**アクセス権**」フィールドでこのレポートを実行し、レポートを使用する権限を持つユーザーの名前を入力し始め、リストに表示されるユーザーを選択します。 レポートを別のユーザーとして実行するように設定すると、ダッシュボードのすべてのビューアに、自分のアクセスレベルに関係なく、同じデータが表示されます。 ユーザーを選択しない場合、各ビューアには自分の権限に基づくデータが表示されます。

      >[!IMPORTANT]
      >
      >選択したユーザーが非アクティブ化されるか、関連するワークスペースまたはレコードタイプへのアクセス権を失った場合、レポートに不完全なデータが表示されるか、レンダリングに失敗する可能性があります。

1. 次の手順に従って、**ビルドテーブル** セクションを設定します。

1. 左側のパネルで、**テーブル列** ![&#x200B; テーブルを作成アイコン &#x200B;](assets/drilldown-column.png) アイコンをクリックします。

   1. 列の追加または削除：

      1. **列を追加**&#x200B;をクリックし、テーブルに列として表示するフィールドを選択します。 列は右側のプレビューセクションに表示されます。
      1. 追加する各列について、上記の手順を繰り返します。

   1. <span class="preview">既定の並べ替えオプションの設定：</span>

      1. <span class="preview">列の並べ替えを有効にするには、**列** タブで、**並べ替え** ![並べ替えアイコン &#x200B;](assets/add-sort-icon.png) アイコンをクリックします。</span>
      1. <span class="preview">昇順または降順をデフォルトとして設定するには、ページの上部にある「**並べ替え**」タブをクリックし、次に、目的の列の横にある「**昇順** ![昇順アイコン &#x200B;](assets/ascending-icon.png)」または「**降順** ![降順アイコン &#x200B;](assets/descending-icon.png)」ソートアイコンをクリックします。 テーブルのプレビューが更新され、新しい並べ替え順序が反映されます。</span>
      1. <span class="preview">列で並べ替える機能を削除するには、ページの上部にある「**並べ替え**」タブをクリックし、目的の列の横にある「**削除** ![昇順アイコン &#x200B;](assets/delete.png)」をクリックします。 テーブルのプレビューが更新され、新しい並べ替え順序が反映されます。</span>

1. 左側のパネルで、**フィルター** ![&#x200B; フィルターアイコン &#x200B;](assets/filter-icon.png) アイコンをクリックし、表示されるデータを決定する条件を設定します。

   詳しくは、「[&#x200B; キャンバスダッシュボードでレポートをフィルタリング &#x200B;](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md)」を参照してください。

1. 左側のパネルで、**グループ設定** ![&#x200B; グループ設定アイコン &#x200B;](assets/drilldown-group-icon.png) アイコンをクリックし、グループ化を追加してレポート行を整理します。

   詳しくは、「[&#x200B; キャンバスダッシュボードでのレポートデータのグループ化](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md)」を参照してください。

1. **保存**&#x200B;をクリックしてレポートを作成し、ダッシュボードに追加します。

## テーブルレポートの例を作成する

この節では、保留中のドキュメント承認を表示するテーブルレポートを作成する手順について説明します。

テーブル レポートの例について詳しくは、[&#x200B; レビューと承認用のレポート ダッシュボードの作成](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-review-and-approval-dashboard.md)を参照してください。

{{step1-to-dashboards}}

1. 左側のパネルで、**Canvas Dashboards**&#x200B;をクリックし、レポートを追加するダッシュボードの名前をクリックします。

1. ページの右上隅にある「**レポートを追加**」をクリックします。

1. 「**レポートを追加**」ボックスで、「**レポートを作成**」を選択します。

1. 左側で、**テーブル**&#x200B;を選択します。

1. 右上隅の「**レポートを作成**」をクリックします。

1. 次の手順に従って、**Details** セクションを設定します。

   1. 「**名前**」フィールドに「_承認待ち_」と入力します。
   1. 「**説明**」フィールドに説明を入力します。 このテキストは、グラフ名の横にツールチップとして表示されます。

1. 次の手順に従って、**ビルドテーブル** セクションを設定します。

   1. 左側のパネルで、**テーブル列** ![&#x200B; テーブル列アイコン &#x200B;](assets/drilldown-column.png) アイコンをクリックします。
   1. 「**列を追加**」をクリックします。
   1. 下にスクロールして、**ドキュメント承認**/**ステータス**&#x200B;を選択します。
   1. 次の列を追加します。

   <table>
    <tr>
    <td><strong>プロジェクト名</strong></td>
    <td>文書バージョン/文書/プロジェクト/名前</td>
    </tr>
    <tr>
    <td><strong>ドキュメント名</strong></td>
    <td>ドキュメントのバージョン/ドキュメント/検索ボックスに「<em>名前</em>」と入力します。</td>
    </tr>
    <tr>
    <td><strong>ドキュメントのバージョン</strong></td>
    <td>ドキュメントのバージョン/ドキュメント/バージョン</td>
    </tr>
    <tr>
    <td><strong>期限</strong></td>
    <td>文書の承認/承認ステージ/期限</td>
    </tr>
    <tr>
    <td><strong>要求者</strong></td>
    <td>文書の承認/承認ステージ / 承認ステージの参加者* / リクエスター/検索ボックスに「<em>名前</em>」と入力します。</td>
    </tr>
    <tr>
    <td><strong>リクエスト日</strong></td>
    <td>文書の承認/承認ステージ/承認ステージの参加者*/作成日時</td>
    </tr>
    <tr>
    <td><strong>承認者</strong></td>
    <td>文書の承認/承認ステージ / 承認ステージの参加者* / 参加者ユーザー/検索ボックスに「<em>名前</em>」と入力します。</td>
    </tr>
    </table>


   * 承認ステージの参加者は、_承認ステージの期間_&#x200B;に切り捨てられます


1. 次の手順に従って、**Filter** セクションを設定します。
   1. 左側のパネルで、**フィルター** ![&#x200B; フィルタータブアイコン &#x200B;](assets/filter-tab.png) アイコンをクリックします。
   1. 「**フィルターを編集**」をクリックしてから、**条件を追加**&#x200B;をクリックします。
   1. 空の条件フィルターをクリックし、**フィールドを選択**&#x200B;をクリックします。
   1. Select **ステータス**。
   1. 演算子を&#x200B;**Equal**&#x200B;に変更し、テキストボックスに「_承認待ち_」と入力します。
      ![保留中の承認テーブル フィルターの例](assets/pending-approval-table-filter.png)
   1. （オプション）以下の「**オプションフィルター**」セクションで説明されているように、追加のフィルターを追加します。
1. 画面の右上隅にある「**保存**」をクリックします。

## テーブルレポートを作成する際の考慮事項

### 財務データを使用したレポート

アクセスレベルで財務データへの表示または編集アクセス権を持つユーザーは、タスクまたはプロジェクトレベルで「財務を表示」権限が削除された場合でも、Canvas ダッシュボードのビジュアライゼーションに財務データが表示されます。

* アクセスレベルでの財務データへの権限を持っていないユーザーの場合、レポートに財務データは表示されません。
* 財務データを表示できるユーザーの場合、既に表示権限を持っているレコード（プロジェクト、タスク、イシューなど）のみが表示されます。 アクセスできないレコードの財務数値は表示されません。
* レポート作成者は、ダッシュボードに財務データを含める際には注意を払い、ダッシュボードを誰と共有するかを慎重に検討し、意図しないアクセスを防ぐ必要があります。

これは既知の制限であり、今後も対処する予定です。

### フィールドセレクターの活用

「**テーブルを作成**」セクションの「**セクション**」ドロップダウンは、フィールドセレクターの選択肢を絞り込み、テーブルレポートの作成時にオブジェクトを見つけやすくするように設計されています。 まず、基本エンティティオブジェクトを選択します。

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

一部の親子関係は、列、フィルター、グループ化で使用できます。 詳しくは、「[Report filter reference for Canvas Dashboards](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md)」の「[子オブジェクトの参照](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects)」を参照してください。

