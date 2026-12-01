---
navigation-topic: get-started-with-workfront
title: 拡張リストを使用
description: 強化リストでは、リスト項目を表示するための表形式が使用され、標準リストとは異なるルックアンドフィールを備えています。
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d8cb4b6666f9b113ebe1b085e0045fd1090f6b8d
workflow-type: tm+mt
source-wordcount: '3716'
ht-degree: 2%
---
# 拡張リストの使用

{{preview-fast-release-general}}

強化されたリストは、Adobe Workfrontの一部の領域で利用できます。 これらのリストは、リスト項目を表示するための表形式を使用し、標準のリストとは異なるルックアンドフィールを備えています。 ビューの管理も強化され、フィルタリング、グループ化、列の管理、検索が行われます。

標準リストについて詳しくは、[Adobe Workfrontでのリストの概要](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md)を参照してください。

>[!NOTE]
>
>強化された各リストは、必要なデータを表示するのに役立つように、異なる設定を行うことができます。 すべてのリストは、この記事に記載されているすべての機能を使用するわけではありません。一部のリストには、そのリストにのみ適用される特殊な機能が含まれている場合があります。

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
   <td>
   <p>コントリビューター以上</p>
   <p>リクエスト以上</p></td>
  </tr>
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 拡張リストを使用するオブジェクト

次に、拡張リスト形式を使用するWorkfront オブジェクトリストの種類と、オブジェクトを表示する権限がある場合にデフォルトで表示される領域の一部を示します。

>[!NOTE]
>
>このリストは包括的なものではありません。 それぞれのオブジェクトリストは、レポートまたはダッシュボードにも表示できます。 例えば、リクエストレポートまたはリクエストレポートを含むダッシュボードには、リクエストのリストも表示されます。

| Workfront リスト | オブジェクトリストの場所 |
| --- | --- |
| 優先度 | <ul><li>ホーム >左側のメニューで「優先度」アイコンを選択します</li><li>メインメニュー/優先度</li></ul> |
| リクエストのリスト | <ul><li>メインメニュー/リクエスト（新しいエクスペリエンスのみ）</li><li>ホームのマイリクエストウィジェット</li></ul> |
| 設定のステータス、優先順位、重大度、条件、および為替レートのリスト | <ul><li>設定/プロジェクト環境設定/ステータス</li><li>設定/プロジェクト環境設定/優先順位</li><li>設定/プロジェクト環境設定/重要度</li><li>設定/プロジェクト環境設定/条件</li><li>設定/プロジェクト環境設定/為替レート</li></ul> |
| 更新フィードのアクションと追跡フィールドのリスト | <ul><li>設定/インターフェイス/フィードの更新/トラッキングされたフィールド タブ</li> <li>設定/インターフェイス/フィードの更新/「アクション」タブ</li></ul> |
| スコアカードのリスト | 設定/スコアカード |
| リスクタイプのリスト | 設定/リスクタイプ |
| レートカードの担当業務と料金のリスト | 設定/レート・カード/レート・カードの選択/担当業務とレート |
| 場所のリスト | 設定/場所 |
| 翻訳のリスト | 設定/ローカライズ |
| 統合のリスト | <ul><li>設定/ドキュメント/SharePointとの連携</li><li>設定/ドキュメント/カスタム統合</li><li>設定/ドキュメント/Experience Manager Assets</li></ul> |
| <span class="preview"> レイアウトテンプレートのリスト </span> | <span class="preview">設定/ インターフェイス / レイアウトテンプレート </span> |
| <span class="preview"> イベント通知のリスト </span> | <ul><li><span class="preview">設定/電子メール/通知/イベント通知</span></li><li><span class="preview"> グループの詳細ページ/イベント通知</span></li></ul> |
| レポートのリスト | メインメニュー/レポート（**共有可能なフォルダーを使用**&#x200B;を有効にする必要があります） |
| キューのトピック、トピックグループ、ルーティングルールのリスト | <ul><li>プロジェクトまたはテンプレート/キュートピック</li><li>プロジェクトまたはテンプレート/トピックグループ</li><li>プロジェクトまたはテンプレート/ルーティングルール</li></ul> |
| スナップショットのリスト | プロジェクト/スナップショット |
| 請求用リソースのリスト | プロジェクト/請求用リソース |
| 先行タスクのリスト | 設定/タスクまたはテンプレートのタスク/先行タスク |
| タスクの新しい高度な割り当て | タスク/割り当て/詳細 |
| ドキュメントのすべてのバージョン表示 | プロジェクト/ドキュメント/ドキュメント詳細/すべてのバージョン |
| ボード管理者ビュー | ボード/管理者ビュー |
| Adobe クラウドストレージのドキュメント | プロジェクト、タスク、イシュー、ポートフォリオ、プログラム、テンプレート、テンプレートタスク/ドキュメント |
| シナリオプラン <!--and initiatives-->のリスト | メインメニュー/シナリオ |
| 目標と進捗状況インジケーターのリスト | <ul><li>メインメニュー/目標</li><li>メインメニュー/目標/進行状況インジケーター</li></ul> |
<!--
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## 拡張リストへの項目の追加

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

表示している強化リストに応じて、次のいずれかの操作を行います。

1. リストの右上にある「**新規**」または「**追加**」の青いボタンをクリックします。 このオプションを選択すると、情報を入力できるダイアログが開きます。 データはテーブルの新しい行として保存されます。

   または

1. リストの下部にある&#x200B;**新しい行**&#x200B;をクリックします。 このオプションを選択すると、テーブルに新しい行が追加されます。 セル内をダブルクリックして、そのセルに情報を入力します。 各セルは、リスト項目のフィールドを表します。 フィールドは、リストに表示される前に存在する必要があります。

   拡張リストでは、次のフィールドタイプをサポートしています。

   * 1行テキスト：英数字の情報を入力できます。
   * 数値：情報は数値形式で入力する必要があります。
   * 通貨：通貨記号の前に番号形式で情報を入力する必要があります。
   * 日付：カレンダーを使用して日付を選択します。
   * 日付と時刻：カレンダーを使用して、日付と時刻を選択します。
   * 単一選択または複数選択ドロップダウン：ドロップダウンメニューから1つまたは複数のオプションを選択します。 リストでサポートされている場合は、結果が見つからないときに、ドロップダウンから新しいオプションを直接作成できます。
   * 先行入力：既存のオブジェクトの名前（グループまたはプロジェクトの名前など）を入力し、候補のリストから名前を選択します。
   * 段落：複数の英数字を入力できます。
   * 担当者（1人または複数）: リスト項目の担当者として1人以上のユーザーを選択します。
   * カラーピッカー：ピッカーからカラーを選択するか、16進数やRGBなどのコードを入力します。

   「担当者」、「単一選択」 ドロップダウンおよび「複数選択」ドロップダウンフィールドは、次のキーボードコマンドをサポートしています。

   * キーボードの上向き矢印と下向き矢印を使用して、アイテムのリスト内を移動します。
   * スペースバーを押して、項目を選択します。
   * Delete キーを押して、選択した項目を削除します。

   >[!NOTE]
   >
   >フィールドタイプごとに編集オプションがあります。 一部のフィールドは読み取り専用の場合があります。
   >
   >すべてのリストがすべてのフィールドタイプをサポートしているわけではないことに注意してください。

![強化リストの例](assets/glist-exchange-rates.png)

## インラインでの項目の編集

一部の拡張リストでは、オブジェクトをインラインで編集できます。 リストに表示されているオブジェクトに関する情報を編集すると、オブジェクトはすぐに更新されます。

リストの内容：

1. 編集する項目を見つけ、リスト内の任意のフィールド内をクリックします。
1. このセル内の情報を編集し、Enter キーを押します。
1. Tab キーを押して、次の編集可能なセルに移動します。
1. すべてのセルの変更が完了したら、Enter キーを押して変更を保存します。

![強化リストをインラインで編集](assets/edit-enhanced-list-inline.png)

## アクションバーを使用したアイテムの編集

強化リストのアクションバーを使用して、リスト内の項目を編集できます。 すべてのアクションバーに同じオプションが含まれているわけではありません。 また、一部のリストでは項目を選択できない場合や、アクションバーを使用できない場合があります。

1. 拡張リスト内の項目の横にあるチェックボックスをオンにします。

   アクションバーが画面の下部に表示されます。

   >[!NOTE]
   >
   >編集するリストに応じて、1つまたは複数の項目を選択して、アクションバーを使用できます。

1. バーのアクションをクリックして項目を編集します。 選択できるアクションの例は次のとおりです。

   * 表示
   * 編集
   * 削除
   * コピー
   * フォルダーに移動
   * 共有

   選択した項目に使用できるアクションがない場合、アクションバーに「使用できるアクションはありません」と表示されます。

   ![&#x200B; アクションバーの例](assets/glist-action-bar-statuses.png)

1. リスト項目のプライマリフィールドにカーソルを合わせ、**詳細** メニュー![詳細メニューアイコン &#x200B;](assets/more-icon.png)をクリックすると、追加のアクションが表示されます。 行動によっては、そのリストに固有のものもあります。

   >[!TIP]
   >
   >プライマリフィールドは、リストの最初の列に表示されます。

   ![その他のメニューの例](assets/glist-more-menu-priorities.png)

## 列のカスタマイズ

拡張リストで表示するオブジェクトに応じて、リストの列を非表示、表示、並べ替えできます。

1. リストの上の&#x200B;**列**&#x200B;をクリックします。

   ![列の表示例](assets/display-columns-090126.png)

1. 切り替えスイッチを使用して、リストの列を表示または非表示にします。

   検索ボックスで列を検索できます。

1. 列を並べ替えるには、**ドラッグ** アイコン ![&#x200B; ドラッグ アイコン &#x200B;](assets/drag-icon.png)をクリックし、列を目的の場所に移動します。 列を移動すると、リストが自動的に変更されます。

   >[!NOTE]
   >
   >プライマリフィールドは、リストの最初の列です。 最初の位置に固定され、列を変更することはできません。 列数が多い場合、プライマリフィールドは左側にフリーズされ、水平にスクロールすると常に表示されます。
   >
   >フィールド名の横にあるアイコンには、テキストや日付フィールドなどのフィールドタイプが表示されます。

   列が非表示の場合、**列** ボタンにインジケーターが表示されます。 列を並べ替えると、インジケーターは表示されません。

   ![非表示の列のインジケーター](assets/glist-columns-hidden-indicator.png)

   一部のリストでは、列自体を好みの順序にドラッグ&amp;ドロップすることもできます。

### 列名の変更

一部の列では、列タイトルのカスタマイズされた名前を保存できます。

1. 列にカーソルを合わせ、下向き矢印をクリックして、**名前を変更**&#x200B;を選択します。

   ![列の名前変更を選択](assets/glist-rename-or-sort-column.png)

1. **名前を変更** ダイアログで、**カスタムラベル** フィールドに列の名前を入力し、**保存**&#x200B;をクリックします。

   新しい列名がリストに表示されます。

### 列マネージャーを使用した列の追加と削除

一部の強化リストで&#x200B;**列マネージャー**&#x200B;を使用すると、リスト上の列を簡単に追加および削除できます。 Workfrontに既に存在するシステムフィールドとカスタムフィールドの両方を、拡張リストに追加または削除できます。

列を追加および削除するには：

1. テーブルの右上隅にある「+」アイコンをクリックして、**列マネージャー** ボックスを開きます。
1. **Available**&#x200B;列で既存のオブジェクトフィールドを検索し、フィールド名の右側にある「+」をクリックして、**Selected**&#x200B;列に追加します。
1. 「**Selected**」列のフィールドの右側にある「 – 」をクリックして、リストから削除します。

   >[!NOTE]
   >
   >一部のフィールドは修正され、削除できない場合があります。

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. （オプション）列を並べ替えるには、**Selected** セクションの列名にカーソルを合わせ、**ドラッグ** アイコン ![&#x200B; ドラッグ アイコン &#x200B;](assets/drag-icon.png)をクリックします。 列を垂直方向に移動して、列を順番に配置します。
1. 「**保存**」をクリックします。

   ![列マネージャー](assets/glist-column-manager.png)

   リストは、選択した内容に従って列を更新します。

## 行のカスタマイズ

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

リスト内のアイテムの合計数を表示するには、次のいずれかの操作を行います。

* 実稼動環境では、次の操作を行います。

  1. 拡張リストを開きます。
  1. リストの一番下までスクロールします。

     適用されたフィルターを考慮して、項目の合計数は、リストの右下隅に表示されます。

<div class="preview">

* プレビュー環境では、次の操作を行います。

  1. 拡張リストを開きます。
  1. 利用可能な場合は、リストの右上隅にあるクイック検索ボックスの左側にある項目の合計数を表示します。
  1. （条件付き）デフォルトで画面に表示されない項目がある場合は、ページをスクロールしてさらに表示します。

</div>

ビューの行の高さを変更するには：

1. 拡張リストの&#x200B;**行の高さ** アイコン ![行の高さアイコン &#x200B;](assets/row-height-icon.png)をクリックします。

   これにより、行の垂直方向の長さが更新されます。 次のオプションから選択します。
   * 低い
   * 標準： これはデフォルトの選択肢です。
   * 中
   * 高い

行の順序を変更するには：

1. 行を好みの順序にドラッグ&amp;ドロップします。

   >[!NOTE]
   >
   >ソートが適用されている場合、行の順序を手動で変更することはできません。

## 拡張リスト要素を更新

次の要素は、強化リストのコンポーネントです。

* **ビュー**: プリセット設定を使用して、リスト内の列、フィルター、グループ化を定義します
* **フィルター**: リストに表示される情報の量を制限します
* **グループ化**：共通フィールドに従ってリスト項目を整理します
* **並べ替え**：特定のフィールドに対して特定した順序に従って、リスト内の項目を並べ替えます
* **検索**：検索キーワードを使用してアイテムをすばやく見つけます

### ビューの適用と作成

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

ビューを適用または作成するには：

1. **ビュー** ドロップダウンをクリックし、既存のビューを選択してリストに適用します

   または

   「**新しいビュー**」をクリックして、ビューを作成します。

1. （条件付き）新しいビューを追加するには、ビューの名前を入力し、**作成**&#x200B;をクリックします。
1. （オプション）列を非表示、表示、または並べ替えます。 詳細については、[拡張リストの列のカスタマイズ &#x200B;](#customize-columns-in-an-enhanced-list)を参照してください。
1. （オプション）リストをフィルタリングします。 詳細については、[拡張リスト内のアイテムのフィルタリング &#x200B;](#filter-items-in-an-enhanced-list)を参照してください。
1. （オプション）リスト内の項目をグループ化します。 詳しくは、この記事の「[拡張リスト内のアイテムをグループ化](#group-items-in-an-enhanced-list)」の節を参照してください。

   ビューの変更は自動的に保存されます。 このビューを次回に適用しても、列とフィルターの設定は設定した方法のまま維持されます。

### ビューを共有

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

**ビュー** ドロップダウンでは、次の3つのセクションにビューが整理されています。

* **システム ビュー**: システム管理者が割り当てたビュー。 システムビューは共有できません。
* **共有ビュー**：他のユーザーが共有したビュー。
* **マイ ビュー**：作成したビューで、他のユーザーと共有できるビュー。 ビューは、他のユーザー、チーム、グループと共有できます。

ビューを共有すると、すべてのビュー要素（列、フィルター、グループ化）が含まれます。

また、カスタムセクションを作成することもできます。 詳しくは、この記事の「[&#x200B; ビューのカスタムセクションの作成](#create-custom-sections-for-views)」セクションを参照してください。

ビューを共有するには：

1. **ビュー** ドロップダウンで、共有する&#x200B;**マイビュー**&#x200B;のビューにカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-icon.png)をクリックし、**共有**&#x200B;をクリックします。
1. 共有ダイアログで、ビューを共有するユーザー、チーム、グループ、会社、または担当業務の名前を入力し、表示されたらリストから選択します。

   受信者に次の権限を付与できます。

   * **ビュー**: ユーザーはビューをリストに適用できますが、共有することはできません。

     ビューアクセス ユーザーがビューを更新すると、それらの変更はユーザーの個人設定に保存されます。 ビュー名（ユーザーの&#x200B;**共有ビュー**&#x200B;内）の青いドットは、ビューに個人更新が適用されていることを示します。

   * **管理**: ユーザーは、ビューの名前を変更、共有、削除したり、ビューの要素を編集したりできます。

     アクセスの管理ユーザーがビューに変更を加えると、ビューを共有しているすべてのユーザーに、ビューがリストに適用されたときに更新が表示されます。

1. 「**保存**」をクリックします。

   ユーザーとビューを共有し、そのアクセス権を削除すると、そのビューはユーザーの&#x200B;**共有ビュー**&#x200B;から削除されます。 アクセス権が削除されたときにユーザーが共有ビューをリストに適用した場合、システムのデフォルトのビューが適用されます。

### ビューをコピー

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

編集する権限がないビューが共有されている場合は、ビューをコピーして新しい名前で保存できます。 ビューをコピーする前に、まずビューを変更する必要があります。

1. 表示ドロップダウンで、の設定を変更し、コピーする&#x200B;**共有ビュー**&#x200B;のビューにカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-icon.png)をクリックし、**環境設定を使用してコピー**&#x200B;をクリックします。

   新しいビューが自動的に作成されます。 コピーされたビューの名前は次のパターンに従います。`Original view name (copy)` ビューの&#x200B;**マイビュー** セクションに表示されます。

   このビューの所有者であり、名前の変更、編集、共有、または削除を行うことができます。 元のビューの所有者がそのビューへの共有アクセス権を削除した場合でも、共有された元のビューをコピーして作成したビューにアクセスできます。

   >[!NOTE]
   >
   >**環境設定を使用してコピー** オプションは、共有されたビューに変更を加えた場合にのみ使用できます。

<!--
At release, replace "Copy a view" section above with this:

### Copy a view

Depending on which environment you use to copy a view, do one of the following actions, described in the next two sections. 

#### Copy a view in the Production environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences** option is only available when you have made changes to a view that was shared with you.

<div class="preview">

#### Copy a view in the Preview environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

There are two ways to copy a view:

* Copy a view with its original settings. This copy option is available for views that you manage, in the **My Views** section, as well as views that you do not have permission to edit, such as system views and views that were shared with you.

   This option removes any settings that you changed in the view and copies the original settings.

* Copy a view that you have modified. This copy option is available for views that you do not have permission to edit, such as system views and views that were shared with you.

   This option copies all modifications that you have made to the view settings.

To copy a view with its original settings:

1. In the Views dropdown, hover over the view in **System Views**, **Shared Views**, or **My Views** that you want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the original view was shared with you and its owner removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy** option is available on all views.

To copy a view with your modifications:

1. In the Views dropdown, hover over the view in **System Views** or **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with my changes**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy with my changes** option is only available when you have made changes to a system view or a view that was shared with you.

</div>

-->

### ビューのリセット

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

編集する権限を持っていないビューが共有され、そのビューを更新した場合は、元のビューに戻すことができます。

1. **ビュー** ドロップダウンで、リセットする&#x200B;**共有ビュー**&#x200B;のビューにカーソルを合わせ、**詳細** メニュー![詳細メニュー](assets/more-icon.png)をクリックし、**デフォルトにリセット**&#x200B;をクリックします。

   ビュー要素（列、フィルターおよびグループ化）は、共有された元の設定にリセットされます。

   >[!NOTE]
   >
   >**既定にリセット** オプションは、共有されたビューに変更を加えた場合にのみ使用できます。

   ![&#x200B; ビューオプションのコピーとリセット &#x200B;](assets/glist-copy-view-shared-with-you.png)

### ビューでの条件付き書式の適用

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

条件付き書式設定を使用すると、共通の基準に基づいてビュー内の重要な情報を強調表示できます。

1. **セルの書式設定** アイコン ![&#x200B; セルの書式設定アイコン &#x200B;](assets/format-cells-icon.png)をクリックします。 **形式** ボックスが開きます。

1. 「**条件を追加**」をクリックします。
1. **If**&#x200B;行で、フィールドを選択し、フィールド値を選択して修飾子を追加します。 選択したフィールドタイプによって修飾子が変更されます。

   >[!TIP]
   >
   >条件付き書式を使用できるのは、拡張リストに表示されるフィールドのみです。

1. （オプション）フィールド値を追加する代わりに、**別のフィールドと比較** アイコン ![別のフィールドと比較](assets/compare-to-another-field-icon.png)をクリックし、選択したフィールドの値と比較するフィールドを選択します。 例えば、リクエスト項目の「件名」フィールドと「説明」フィールドを比較できます。

   >[!TIP]
   >
   >リスト表示に表示されるフィールドのみが、条件付き書式設定に使用できます。 比較するフィールドは同じタイプである必要があります。

1. （オプション） **If**&#x200B;行の&#x200B;**条件を追加**&#x200B;をクリックして、同じルールにさらに条件を追加します。

   >[!TIP]
   >
   >条件付きルールには最大10個の条件を追加でき、1つのフィールドには最大20個のルールを追加できます。

1. 条件間の&#x200B;**または** コネクタをクリックして&#x200B;**および**&#x200B;に変更し、複数の条件を同時に満たす必要があることを示します。 **または**&#x200B;が既定のコネクタです。
1. **形式**&#x200B;行で、書式設定する列を示すフィールドを選択します。
1. （オプション）選択したフィールドの横にある&#x200B;**カラーサークル** アイコン ![&#x200B; カラーフォーマットアイコン &#x200B;](assets/color-format-icon.png)をクリックして展開し、**セルの塗りつぶし**&#x200B;領域で別の色を選択して、セルの背景の色を変更するか、**テキストの色**&#x200B;領域から色を選択して、セルのテキストの色を変更します。
1. **テキスト形式** アイコン ![&#x200B; テキスト形式アイコン &#x200B;](assets/text-format-icon.png)をクリックし、次のオプションから選択してセル内のテキストを書式設定します。
   * 太字
   * 斜体

1. **行に適用**&#x200B;設定を有効にして、条件を満たすフィールドの行全体に書式を適用します。

1. （オプション）「**形式**」ボックスの「**条件を追加**」をクリックして、別のフィールドに別のルールを追加し、上記の手順を繰り返します。
1. （オプション）「**すべてをクリア**」をクリックして、すべての書式設定を削除します。
1. 「**形式**」ボックスの外側をクリックして閉じます。

   リストビューに戻ります。
   書式設定は、リスト表示にすぐに適用されます。
   「**セルを書式設定**」アイコンの横に青い点があり、ビューに特殊な書式設定が適用されていることを示します。

### 拡張リスト内のアイテムをフィルタリング

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

フィルターを使用すると、リストに表示する情報の量を減らすことができます。

1. リストの上にある&#x200B;**フィルター**&#x200B;をクリックします。
1. フィルターボックスで、**条件を追加**&#x200B;をクリックします。
1. フィルタリングするフィールドを選択します。
1. フィルター修飾子を選択します。例えば、「次のいずれかである」、「次のいずれでもない」、「次の前である」、「次の後である」などです。 修飾子オプションは、フィルタリングするフィールドのタイプによって異なります。

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. フィールドの値を選択します。 フィルタリングするフィールドタイプに応じて、リストから項目を選択するか、検索するか、カレンダーを使用して日付範囲を選択するように求められることがあります。

   ![拡張リストのフィルター](assets/glist-filter-with-options.png)

   フィルターは自動的にリストに適用されます。

   >[!TIP]
   >
   >パーソナライズされたフィルターを適用するには、フィールド値に次のいずれかのオプションを選択します。
   >
   >* ユーザーを参照するフィールドでログイン ユーザーを参照するには、**ユーザー（ログイン ユーザー）**&#x200B;を指定します。
   >
   >* **マイチーム**&#x200B;または&#x200B;**マイホームチーム**&#x200B;は、チームを参照するフィールドでチームを参照します。
   >
   >* **マイグループ**&#x200B;または&#x200B;**マイホームグループ**&#x200B;は、グループを参照するフィールドでグループを参照します。
   >
   >* **会社**&#x200B;は、会社を参照するフィールドで会社を参照します。
   > 
   >* **自分の役割**&#x200B;または&#x200B;**自分の主な役割**&#x200B;を参照して、役割を参照するフィールドで自分の担当業務を参照します。

1. 「**条件を追加**」をクリックして、フィルターに別の条件を追加します。

   ANDまたはOR コネクタを使用して、複数のフィルタを結合できます。

1. フィルターが適用されると、**フィルター** オプションをもう一度開いて、フィルターオプションを変更するか、すべてのフィルターをクリアできます。

   フィルターがリストに適用されると、**フィルター** ボタンにインジケーターが表示されます。

   ![&#x200B; フィルターが適用されたインジケーター](assets/glist-filter-applied-indicator.png)

### 拡張リスト内のグループ項目

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

グループ化は、リスト上のオブジェクトを特定の条件に基づいて領域に分割します。

Workfrontでは、事前に定義されたグループ化の数が限られているため、グループ化を変更することはできません。

1. リストの上にある「**グループ化**」をクリックします。
1. グループ化を選択してリストを整理します。

   ![&#x200B; グループ化を選択](assets/glist-grouping-choose-a-group-by.png)

1. 「**すべてを折りたたむ**」をクリックすると、すべてのグループが折りたたまれたリストが表示されます。 既定のオプションは、すべてのグループが展開されたリストを表示することです。<!--Delete this line at January release-->
1. グループ化を適用すると、「グループ化」オプションをもう一度開いて、すべてのグループ化を一度に折りたたんだり展開したり、グループ化を変更して別のフィールドでグループ化したり、すべてのグループ化をクリアしたりできます。

   ![拡張リストでのグループ化](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   グループ化がリストに適用されると、**グループ化** ボタンにインジケーターが表示されます。

   ![適用されたインジケーターのグループ化](assets/glist-grouping-applied-indicator.png)

   <span class="preview"> リスト内のすべてのグループを折りたたんだり展開したりするには、最初の列の見出しの横にある矢印をクリックします。</span>

   <span class="preview">![すべてのグループを折りたたむ](assets/collapse-expand-all-groupings.png)</span>

### 拡張リストで並べ替え

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

個々の列を並べ替えるには：

1. 列にカーソルを合わせ、下向き矢印をクリックして&#x200B;**並べ替え**&#x200B;を選択します。

   列名の横にあるアイコンは、リストがその列内の値と並べ替え方向で並べ替えられることを示します。

   >[!NOTE]
   >
   >リストによっては、一部の列が並べ替えられない場合があります。

   ![列で並べ替え](assets/glist-sort-by-column.png)

1. （オプション）グループ化で作業を並べ替えるには、**グループ化**&#x200B;をクリックし、適用されたグループ化の行に移動し、並べ替えドロップダウンをクリックして、昇順または降順を選択します。

   ![&#x200B; グループ化で並べ替え](assets/sort-in-groups.png)

   >[!TIP]
   >
   >並べ替え順序は、並べ替えるフィールドの種類によって異なります。

## 強化リストでの検索

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

1. リストの右上隅にある「**検索**」ボックスに、検索するキーワードを入力します。

   実稼動環境では、入力時に結果がリスト内でハイライト表示されます。

   <span class="preview"> プレビュー環境では、検索条件に一致する項目のみを表示するようにリストがフィルタリングされます。 クイック検索ボックスの左側にあるレコードの合計数は、見つかったアイテム数に置き換えられます。</span>

   ![検索語句が強調表示されました](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >検索では、すべてのリスト項目のすべての列が表示されます。 リストが長い場合、検索には、スクロールして表示する必要がある項目が含まれます。 リストがフィルタリングされると、検索では現在表示されている内容のみが表示されます。

## 拡張リストの書き出し

>[!NOTE]
>
>すべての強化リストに、この節で説明する要素がすべて含まれているわけではありません。

拡張リストの情報の一部を.CSVまたはExcel ファイルに書き出すことができます。

1. 拡張リストから、ページの右上隅にある「**書き出し**」をクリックします。
1. 次のいずれかのオプションを選択します。

   * CSV
   * XLSX
1. ファイルを保存する場所を参照してから保存します。

<!--

<div class="preview">

## Create custom sections for views

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

In addition to the default sections that list views are organized by, you can add custom sections.

1. (Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-icon.png) > **Move to section** > choose a section to move the view to another section

   Or

   Click **New section** to create a section.

   The **New section** box opens.
1. (Conditional) In the **New section** box, add a name for the section, then click **Create**.


   The view you selected is placed under the new section. You can move views between sections any time.
   Sections you create are visible only to you. Other users can create their own sections.

1. (Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-icon.png), then click **Rename** to rename a section.

</div>
-->


