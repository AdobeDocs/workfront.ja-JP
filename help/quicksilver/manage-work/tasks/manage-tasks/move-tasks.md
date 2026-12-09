---
product-area: projects
navigation-topic: manage-tasks
title: タスクの移動
description: Adobe Workfront では、様々なプロジェクトや様々な親タスクにタスクを移動できます。
author: Alina
feature: Work Management
exl-id: 93295d70-a6cf-46ca-b621-228fa6c983f5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/z9M0v1xzWUeSUQ32-8op0x9EgCAW1Ta7y2yfU7H2m7k
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 41%
---
# タスクの移動

<!--Audited: 5/2025-->


<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


Adobe Workfront では、次のオブジェクト間でタスクを移動できます。

* プロジェクトに対するアドホックタスク。
* プロジェクトから別のプロジェクトへのタスク。
* 別のプロジェクトの別の親の下にあるプロジェクトのタスク。
* 同じプロジェクト内の別の親の下のタスク。

タスクをタスクレベルで移動したり、タスクのリストからタスクを移動したりできます。

1つのタスクを移動することも、タスクのリストから一度に複数のタスクを移動することもできます。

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
   <td> <p>標準 </p> 
 <p>Work またはそれ以上</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>タスクおよびプロジェクトへのアクセスを編集</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> <p>タスクに対する権限を管理</p> <p>タスクの追加が可能な、プロジェクトに対する参加以上の権限</p>  </td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td> <p>New: Standard </p> 
 <p>or</p>  
<p>Current: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Tasks and Projects</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the tasks</p> <p>Contribute or higher permissions to the project with ability to Add Tasks</p>  </td> 
  </tr> 
 </tbody> 
</table>
-->

## タスクを移動する際の考慮事項

タスクを移動する際は、以下の点を考慮してください。

* システム管理者またはグループ管理者は、「ユーザーがタスクを移動できるようにする」設定や「設定」エリアの「ログ時間に関する問題」設定に応じて、ログ時間が発生したタスクの移動を禁止することができます。 詳しくは、[システム全体のタスクおよびイシューの環境設定の指定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)を参照してください。

* あるプロジェクトから別のプロジェクトにタスクを移動すると、タスクの日付が再計算される場合があります。 再計算では、新規プロジェクトが使用するスケジュールと、プロジェクトのスケジュールの基点情報が考慮されます。

* 移動プロセス中に、タスクに関連付けられている一部の項目を、移動したタスクに移動できます。 ただし、デフォルトでは、次のオブジェクトは移動されたタスクに転送されます。

  * イシュー
  * ログに記録された時間数
  * ユーザーコメント
  * カスタムフォームとカスタムフィールド情報
  * サブタスク

* デフォルトでは、次の項目はタスクと一緒に移動しません。

  * マイルストーン

* 従来のWorkfront ストレージとAdobe クラウドストレージの両方を使用している場合は、同じストレージモデルを使用するプロジェクト間でタスクを移動できます。 また、従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクを移動することもできます。 タスクをAdobe クラウドストレージプロジェクトから従来のWorkfront ストレージプロジェクトに移動することはできません。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクトポータビリティ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)を参照してください。

* タスクを従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに移動する場合：

  * サブタスクとイシューは、タスクとともに移動します。
  * ドキュメント、ファイルフォルダー、プルーフ、承認のワークフローは、元のプロジェクトに残ります。
  * 作業の承認と解決オブジェクトリンクが削除されます。
  * コメントのドキュメントの添付ファイルは削除されます。

  名前がWorkfront クラウドストレージの命名規則に従っていない場合、Adobeはタスクとそのサブタスクの名前を自動的に変更します。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクト命名ルール &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)を参照してください。

## リスト内のタスクを移動

{{step1-to-projects}}

1. **プロジェクト** ページで、移動するタスクまたはタスクを含むプロジェクトを選択します。
1. 左パネルの「**タスク**」をクリックしてタスクリストを表示します。
1. **プランモード** アイコン ![&#x200B; プランモードアイコン &#x200B;](assets/plan-mode.png)をクリックし、**自動保存** トグルが有効になっていることを確認してから、移動するタスクを選択します。

   ![自動保存オプション &#x200B;](assets/autosave-icon.png)

   >[!IMPORTANT]
   >
   >「**自動保存**」切替スイッチが無効な場合は、タスクを移動できません。

1. （オプションおよび条件付き）選択したタスクを同じプロジェクト内で移動する場合は、選択したタスクをクリックし、プロジェクト上の移動先にドラッグ&amp;ドロップします。 タスク階層が変更されると、すぐに保存され、各タスクに関連付けられた情報がタスクとともに移動されます。

1. （条件付き）移動する 1 つ以上のタスクを選択し、次のいずれかの操作を行います。

   * タスクリストの上部にある&#x200B;**詳細** メニュー![詳細アイコン &#x200B;](assets/main-more-icon.png)をクリックし、**移動先**&#x200B;をクリックします。
   * 選択したタスクを右クリックし、**移動先**&#x200B;をクリックします。
   * 1つのタスクを選択する際に、リスト内のタスク名の横にあるタスクリスト ![&#128279;](assets/more-icon-task-list.png)の&#x200B;**詳細** メニュー詳細アイコンをクリックし、**移動先**&#x200B;をクリックします。

   「**タスクを移動**」ボックスが表示されます。

1. この記事の「[&#x200B; タスクレベルでのタスクの移動](#move-a-task-at-the-task-level)」の節で説明しているように、タスクの移動を続行します。

   <!--
   is this still accurate?!
   -->

## タスクレベルでタスクを移動 {#move-a-task-at-the-task-level}

タスクのリストからタスクを移動するだけでなく、タスクを開いた後にタスクレベルで移動することもできます。

1. Workfront システム内のタスクを検索して見つけます。
1. タスクの名前をクリックして開きます。
1. タスク名の横にある&#x200B;**詳細** ドロップダウンメニュー![詳細アイコン &#x200B;](assets/main-more-icon.png)をクリックし、**移動先**&#x200B;をクリックします。 **タスクの移動** サイドパネルが表示されます。

1. （オプション）**タスク名**&#x200B;を更新します。 タスクは、新しい場所の新しい名前で移動します。

   >[!TIP]
   >
   >リスト内の複数のタスクを移動する場合、**タスク名** フィールドはグレー表示になり、編集できません。 **タスク名** フィールドにカーソルを合わせると、選択したすべてのタスクのリストが表示されます。
   >
   >
   >![&#x200B; タスク名を表示](assets/move-task-multiple-tasks-box-with-list-of-task-names-nwe-350x142.png)

1. 「**Select Destination Project**」フィールドに、タスクの移動先となるプロジェクトの名前を入力します。 同じプロジェクト内でタスクを移動する場合は、現在のプロジェクトの名前を入力します。

   >[!TIP]
   >
   >* プロジェクト名では大文字と小文字が区別されます。
   >* プロジェクトを検索するには、参照番号を入力するか、プロジェクトのIDを入力します。 これにより、同じ名前のプロジェクトを区別できます。
   >* リストには 100 個のプロジェクトのみが表示されます。

1. （条件付き）プロジェクトにアクセスできない場合は、**アクセスをリクエスト**&#x200B;をクリックします。
1. （条件付き）宛先プロジェクトのいずれかのタスクにタスクを追加するアクセス権がある場合は、アクセス権を要求せずにタスクを宛先プロジェクトに引き続き移動します。

   ![&#x200B; アクセスを要求せずにタスクを移動する](assets/move-task-request-access-from-project-nwe-350x120.png)

   >[!TIP]
   >
   >Workfront管理者がこれらのプロジェクトにタスクを追加できない場合、選択したプロジェクトが「承認待ち」、「完了」、または「停止」の場合にも、同様のメッセージが表示されます。 詳しくは、[システム全体のプロジェクト環境の設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。

1. （オプション）「**オプション**」セクションで、次の表に示す項目のいずれかを選択解除して、移動したタスクから削除します。 デフォルトでは、すべてのオプションが選択されています。

   >[!IMPORTANT]
   >
   >**Options** リストの項目を選択解除すると、データが失われます。 既存のタスクの情報は削除され、復元できません。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">すべて選択</td> 
      <td>タスクを新しい場所に移動する際にタスクからすべての情報を削除するには、このオプションの選択を解除します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">制約</td> 
      <td> <p>タスク制約は、プロジェクトのスケジュールモードの設定に応じて、「できるだけ早く」または「できるだけ遅く」に設定されます。</p> <p> 選択すると、タスクの現在の制約がタスクと共に転送されます。 </p> 
      <p>注意：日付固有の制約を持つタスクを別のプロジェクトに移動またはコピーする場合、そのタスクの制約の日付が新しいプロジェクトの日付の外にある場合、タスク制約は「可能な限り早く」または「可能な限り遅く」に変更されるか、プロジェクトの予定開始日または予定完了日が調整されます。

   次に、日付固有の制約の例を示します。
   <ul>
      <li> 開始日</li>
      <li> 指定日に終了</li>
      <li> 指定日以降に開始</li>
      <li> 指定日までに開始</li>
      </ul>

   詳しくは、<a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">タスク制約の概要</a>を参照してください。</p> </td>
   </tr> 
     <tr> 
      <td role="rowheader">割り当て</td> 
      <td> <p>すべての割り当てがタスクから削除されます。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">承認プロセス</td> 
      <td><p>すべての承認プロセスがタスクから削除されます。</p>
      <p>タスクを従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに移動すると、このオプションは選択解除され、使用できなくなります。</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">進捗状況</td> 
      <td>タスクのステータスは「新規」に設定されます。 それ以外の場合は、既存のタスクのステータスが保持されます。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">財務情報</td> 
      <td>タスクの財務情報が削除され、Workfront ではタスクの「コストタイプ」を「コストなし」に、「収益タイプ」を「請求不可」に更新します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">すべての先行タスク</td> 
      <td> <p>選択すると、タスクを別のプロジェクトに移動する際に、依存関係がプロジェクト間の先行タスクになります。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">ドキュメント</td> 
      <td> <p>タスクに添付されたドキュメントは、移動されたタスクに転送されません。 これには、バージョン、プルーフ、およびリンクされたドキュメントが含まれます。</p> <p>これには、ドキュメントの承認は含まれません。 タスクを移動する際に、ドキュメント承認を移動することはできません。</p> 
      <p>注：タスクと一緒にドキュメントを移動しないことを選択した場合、ドキュメントは削除され、30日間ごみ箱に入れられます。 管理者はそれらのドキュメントを復元でき、移動先のタスクで復元されます。 </p>

   <p>タスクを移動した後に削除すると、復元されたドキュメントは、ドキュメントを復元した管理者のユーザーページのドキュメントエリアに配置されます。</p>

   <p>タスクを従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトに移動すると、このオプションは選択解除され、使用できなくなります。 ドキュメントは元のプロジェクトに残ります。</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">リマインダー通知</td> 
      <td>タスクのリマインダーは、移動先のタスクには転送されません。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">費用</td> 
      <td>タスクに記録された費用は、移動先のタスクには転送されません。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">権限</td> 
      <td> <p>Workfront は、タスクの共有リストに表示されているすべてのエンティティの名前を削除します。 </p> </td> 
     </tr> 
    </tbody> 
   </table>



1. （オプション）「**Selectの親**」セクションで、移動先プロジェクトのタスクを選択します。移動先のタスクの親になります。

   >[!TIP]
   >
   >リスト内の複数のタスクを移動するように選択すると、選択したすべてのタスクが、選択した親の子になります。

   次のいずれかの操作を行って、親を選択します。

   * タスクリストのプロジェクト計画で親の 1 つを選択します。
   * 検索アイコン ![検索アイコン](assets/search-icon.png) をクリックし、名前で親タスクを検索します。

   タスクがリストに表示されます。

   ![検索機能によるタスク移動時の親タスクの選択](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

   >[!NOTE]
   >
   >親タスクを選択しない場合、タスクはサブタスクではなくメインタスクとして移動され、宛先プロジェクトのタスクリストの最後に配置されます。

1. 「**タスクを移動**」をクリックします。 タスクは、親タスクのサブタスクまたはプロジェクトの最後のタスクとして、指定されたプロジェクトに移動します。
