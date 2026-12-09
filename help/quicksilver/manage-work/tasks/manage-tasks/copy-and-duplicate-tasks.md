---
product-area: projects
navigation-topic: manage-tasks
title: タスクのコピーと複製
description: タスクをプロジェクトから別のプロジェクトにコピーしたり、同じプロジェクト内でタスクを複製したりすることができます。
author: Alina
feature: Work Management
exl-id: daf89062-cf58-4c39-83ff-727d969a9630
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/4woD6-qOZKqPQvGDYALAku7uX3-wD90jxj58zAjc2N0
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
source-wordcount: '1937'
ht-degree: 79%
---
# タスクのコピーと複製

タスクをプロジェクトから別のプロジェクトにコピーしたり、同じプロジェクト内でタスクを複製したりすることができます。

一度に 1 つまたは複数のタスクを、または親タスクをコピーまたは複製できます。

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
   <td> <p>標準</p> 
   <p>Work またはそれ以上</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>タスクおよびプロジェクトへのアクセスを編集</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> <p>タスクに対する管理権限</p> <p>プロジェクトに対する参加以上の権限</p> 
   </td> 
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
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Current license: Standard</p> 
   Or
   <p>Legacy license: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to Tasks and Projects</p> <p><b>NOTE</b>
   
   If you still don't have access, ask your Workfront administrator if they set additional restrictions in your access level. For information on how a Workfront administrator can modify your access level, see <a href="../../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md" class="MCXref xref">Create or modify custom access levels</a>.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a task</p> <p>Contribute or higher permissions to the project</p> 
   <p>For information on requesting additional access, see <a href="../../../workfront-basics/grant-and-request-access-to-objects/request-access.md" class="MCXref xref">Request access to objects </a>.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## タスクをコピーする際の考慮事項

タスクをコピーする際は、以下の点を考慮してください。

* あるプロジェクトから別のプロジェクトにタスクをコピーすると、タスクの日付が再計算される場合があります。 再計算では、新規プロジェクトが使用するスケジュールと、プロジェクトのスケジュールの基点情報が考慮されます。
* カスタムフォームはタスクと共にコピーされます。 カスタムフィールドの情報は、タスクのコピー時にカスタムデータのコピーを選択した場合にのみ、コピーされたタスクに転送されます。
* コピー処理中に、テンプレートタスクに関連付けられた項目をコピーされたタスクにコピーすることを選択できます。 ただし、デフォルトでは、次のオブジェクトはコピーされたタスクに転送されません。
  * イシュー
  * ログに記録された時間数
  * ユーザーコメント <!--not sure about this, enable only if requested by users and verified by Product: System activity comments transfer to the new task if they relate to information that you specifically select to be copied. For example, if you select to copy Expenses to the new task, system comments that identify adding expenses to the task will transfer to the copied task. -->
* 次の項目は、コピーされたタスクにデフォルトで移動します。

  * マイルストーンはコピーされたタスクに転送され、元のタスクから削除されます。
  * サブタスクは新しいタスクに移行します。

* リスト内のタスクを編集する場合は、一度に 1 つのタスクをコピーすることも、一度に複数のタスクをコピーすることもできます。

* 従来のWorkfront ストレージとAdobe クラウドストレージの両方を使用している場合は、同じストレージモデルを使用するプロジェクト間でタスクをコピーできます。 また、従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクをコピーすることもできます。 Adobe クラウドストレージプロジェクトから従来のWorkfront ストレージプロジェクトにタスクをコピーすることはできません。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクトポータビリティ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)を参照してください。

* 従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクをコピーする場合：

  * サブタスクはコピーに含まれます。
  * ドキュメント、ファイルフォルダー、プルーフ、作業の承認はコピーされません。
  * コメントおよびコメントのドキュメント添付ファイルはコピーされません。

  名前がWorkfront クラウドストレージの命名規則に従っていない場合、Adobeは、コピーされたタスクとそのサブタスクの名前を自動的に変更します。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクト命名ルール &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)を参照してください。

## リスト内のタスクをコピー {#copy-tasks-in-a-list}

1. コピーする 1 つまたは複数のタスクを含むプロジェクトに移動します。

   または

   タスクレポートに移動します。

1. （条件付き）タスクを含むプロジェクトを開いた場合は、左側のパネルで「**タスク**」をクリックします。
1. **プランモード** アイコン ![&#x200B; リストモードまたは保存モードアイコン &#x200B;](assets/qs-list-mode-or-save-mode-icon-small.png)をクリックし、**自動保存** オプションが有効になっていることを確認します。

   ![自動保存アイコンがオンでハイライト表示されました](assets/autosave-icon-on-highlighted-350x202.png)

   >[!IMPORTANT]
   >
   >変更を自動的に保存する場合にのみ、リスト内のタスクをコピーすることができます。 タスク編集時の保存オプションについて詳しくは、[リスト内のタスクを編集](../../../manage-work/tasks/manage-tasks/edit-tasks-in-a-list.md)を参照してください。

1. コピーするタスクを選択し、以下のいずれかを行います。

   * タスクリストの上部で、**その他メニュー**&#x200B;をクリックし、続いて&#x200B;**コピー先**&#x200B;をクリックします。
   * 選択したタスクを右クリックし、**コピー先**&#x200B;をクリックします。
   * 1つのタスクを選択する際に、リスト内のタスク名の横にあるタスクリスト ![&#128279;](assets/more-icon-task-list.png)の&#x200B;**詳細** メニュー詳細アイコンをクリックし、**から**&#x200B;にコピーをクリックします。

   ![&#x200B; リスト内のタスクをコピー](assets/copy-task-in-list-nwe-350x131.png)

1. 「[タスクレベルでタスクをコピー](#copy-a-task-at-the-task-level)」の節の説明に従って、ステップ 4 からタスクのコピーを続行します。

   <!--
      (NOTE: is this still accurate?!)
   -->

## タスクレベルでタスクをコピー {#copy-a-task-at-the-task-level}

タスクリスト内のタスクをコピーするだけでなく、タスクを開いてからコピーすることもできます。

1. Workfront システム内のタスクを検索して見つけます。
1. タスクの名前をクリックして開きます。
1. タスクの名前の横にある&#x200B;**詳細** ドロップダウンメニュー![詳細メニュー](assets/qs-more-menu.png)をクリックし、**コピー先**&#x200B;をクリックします。

   ![&#x200B; タスクレベルのオプションへのタスクコピー](assets/taskcopy-to-at-the-task-level-nwe-350x200.png)

   「タスクをコピー」ボックスが表示されます。

1. （オプション）**タスク名**&#x200B;を更新します。

   >[!TIP]
   >
   >リスト内の複数のタスクをコピーする場合、このフィールドはグレー表示になり、編集できません。 タスク名フィールドにポインタを合わせると、選択したすべてのタスクのリストが表示されます。
   >
   >![&#x200B; タスクを複数のタスク ボックスにコピー](assets/copy-task-multiple-tasks-box-with-list-of-task-names-nwe-350x130.png)

1. タスクをコピーする&#x200B;**宛先プロジェクト**&#x200B;の名前を「**宛先プロジェクトを選択**」フィールドに入力します。

   >[!TIP]
   >
   >* プロジェクトの名前では、大文字と小文字を区別します。
   >* 参照番号を入力したり、プロジェクトの ID を入力したりすることもできます。 これは、同じ名前のプロジェクトを区別するのに役立ちます。
   >* リストには 100 個のプロジェクトのみが表示されます。

   デフォルトでは、現在のプロジェクト名が表示されます。 同じプロジェクト内のタスクをコピーする場合は、このフィールドを変更しないでください。

1. （条件付き）選択したプロジェクトへのアクセス権がない場合は、「**アクセスをリクエスト**」をクリックして、プロジェクトへのアクセス権をリクエストします。
1. （条件付き）対象プロジェクトのタスクの 1 つにタスクを追加するアクセス権がある場合は、アクセスをリクエストせずに、引き続き選択した対象プロジェクトにタスクをコピーします。

   ![&#x200B; プロジェクトからのタスク要求アクセスのコピー](assets/copy-task-request-access-from-project-nwe-350x125.png)

   >[!TIP]
   >
   >Workfront 管理者がプロジェクトにタスクを追加できないようにしている場合は、選択したプロジェクトが承認保留中、完了または停止の状態にある場合にも、同様のメッセージが表示されます。 詳しくは、[システム全体のプロジェクト環境の設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。

1. タスクと共にコピーしないタスク属性は、左パネルで「**オプション**」をクリックして選択を解除します。 デフォルトでは、すべてのオプションが選択されています。

   >[!TIP]
   >
   >「**すべて選択**」を選択してから選択を解除すると、すべてのオプションの選択を解除できます。

   次のオプションの選択を解除すると、コピーしたタスクに転送されません。 次の表は、オプションの選択を解除した場合の動作を示しています。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">制約</td> 
      <td> <p>タスク制約は、プロジェクトのスケジュールモードの設定に応じて、「できるだけ早く」または「できるだけ遅く」に設定されます。</p> <p> 選択すると、タスクの現在の制約がコピーされたタスクに転送されます。 </p> <p>メモ：日付指定の制約があるタスクを別のプロジェクトに移動またはコピーする際、タスク制約の日付が新しいプロジェクトの日付の外にある場合、タスク制約が「できるだけ早く」または「できるだけ遅く」に変更されるか、プロジェクトの予定開始日または予定完了日が調整されます。 日付固有の制約の例には、「開始日」、「終了日」、「開始日」、「開始日」などがあります。タスクの制約と、タスクの制約またはプロジェクトの日付に影響を与える方法について詳しくは、<a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref"> タスクの制約の概要</a>を参照し、特定の制約を探してください。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">割り当て</td> 
      <td> <p>すべての割り当てがタスクから削除されます。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">承認プロセス</td> 
      <td><p>すべての承認プロセスがタスクから削除されます。</p>
      <p>従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクをコピーする場合、このオプションは選択解除され、使用できなくなります。</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">進捗状況</td> 
      <td>タスクのステータスは「新規」です。 それ以外の場合、コピーされたタスクは既存のタスクのステータスを維持します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">財務情報</td> 
      <td>タスクの財務情報が削除されます。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">すべての先行タスク</td> 
      <td> <p>つまり、依存関係はコピーされたタスクに引き継がれません。 </p> <p>選択すると、コピーされたタスクのグループ内の先行タスクは保持され、その他は削除されます。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">ドキュメント</td> 
      <td> <p>タスクに添付されたドキュメントは、コピーされたタスクには転送されません。 これには、バージョン、プルーフ、およびリンクされたドキュメントが含まれます。</p> <p>これにはドキュメントの承認は含まれません。 タスクをコピーする際にドキュメントの承認をコピーすることはできません。</p>
      <p>従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクをコピーする場合、このオプションは選択解除され、使用できなくなります。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">リマインダー通知</td> 
      <td>タスクのリマインダーは、コピーされたタスクには転送されません。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">費用</td> 
      <td>タスクに記録された費用は、コピーされたタスクには転送されません。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">権限</td> 
      <td>Workfront は、タスクの共有リストに表示されているすべてのエンティティの名前を削除します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">カスタムデータ</td> 
      <td> <p>カスタムフィールドの値はクリアされ、カスタムフォームはコピーされたタスクに転送されます。 </p> <p>選択すると、カスタムフィールドのフォームと値の両方がコピーされたタスクに転送されます。 </p> </td> 
     </tr> 
    </tbody> 
   </table>

1. （オプション）左パネルで「**親を選択**」をクリックし、コピー先のプロジェクトでコピーしたタスクの親にするタスクを選択します。

   >[!TIP]
   >
   >リスト内の複数のタスクをコピーするように選択すると、選択したすべてのタスクが、選択した親の子になります。

   次のいずれかの操作を行って、親を選択します。

   * タスクリストのプロジェクト計画で親の 1 つを選択します。
   * 検索アイコン ![検索アイコン](assets/search-icon.png) をクリックし、名前で親タスクを検索します。

   タスクがリストに表示されます。

   ![検索機能によるタスク移動時の親タスクの選択](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)

1. 親が見つかったら、その親のラジオボタンを選択します。

   親タスクを選択しない場合、タスクはサブタスクではなくメインタスクとしてコピーされ、宛先プロジェクトのタスクリストの最後に配置されます。

1. 「**タスクをコピー**」をクリックします。

   または

   リスト内の複数のタスクを選択する場合、**タスクをコピー**&#x200B;をクリックします。
   コピーされたタスクは指定したプロジェクト上にあり、選択した親タスクのサブタスクか、プロジェクト上の最後のタスクになります。

## タスクを複製

同じプロジェクトで同一のタスクが必要な場合は、タスクリスト内のタスクをすばやく複製できます。

* [タスクを複製する際の考慮事項](#considerations-for-duplicating-tasks)
* [タスクを複製](#duplicate-tasks)

### タスクを複製する際の考慮事項 {#considerations-for-duplicating-tasks}

* タスクリスト内のタスクを複製できるのは、タスク番号で並べ替えられている場合のみです。
* 新しいタスクは元のタスクと同じ名前になります。
* 新しいタスクに複製する情報を選択することはできません。 デフォルトでは、元のタスクの親関係を含むほとんどの情報が、複製されたタスクに転送されます。
* 次の項目は、新しいタスクには転送されません。

  * ログに記録された時間数
  * メモ
  * イシュー
  * コピーされたタスクの同じグループに属する先行タスクのみが、その後続タスクと共にコピーされます。

    **例**

    例えば、タスク 2 とその先行タスク 1 を同時にコピーすると、タスク 2 のコピーとタスク 1 のコピーが作成されます。 タスク 1 のコピーは、タスク 2 のコピーの先行タスクとなります。 ただし、タスク 2 だけをコピーしてその先行タスクをコピーしない場合、そのコピーには先行タスクがありません。

* 親タスクを複製すると、子タスクを選択していない場合でも、すべての子タスクが複製されます。
* 同時に 1 つまたは複数のタスクを複製できます。

  ただし、連続していない複数のタスクを同時に複製することはできません。

* マイルストーンは新しいタスクに移動され、元のタスクから削除されます。

### タスクを複製

1. 複製する 1 つまたは複数のタスクを含むプロジェクトに移動します。
1. 左側のパネルの「**タスク**」をクリックします。
1. 次のいずれかの操作を行います。

   * （条件付き） **プランモード** アイコン ![&#x200B; リストモードまたは保存モードの小さなアイコン &#x200B;](assets/qs-list-mode-or-save-mode-icon-small.png)をクリックし、**自動保存** オプションが有効になっていることを確認し、複製するタスクを選択してから、**詳細メニュー** ![詳細メニュー](assets/qs-more-menu-29x11.png) > **複製**&#x200B;をクリックします。

     ![&#x200B; リストメニュー項目のタスクを複製](assets/duplicate-tasks-in-list-nwe-350x196.png)

   * （条件付き） **プランモード** アイコン ![&#x200B; リストモードまたは保存モードの小さなアイコン &#x200B;](assets/qs-list-mode-or-save-mode-icon-small.png) > **手動保存** > **標準**&#x200B;または&#x200B;**タイムライン計画**&#x200B;をクリックし、次の操作を行います。

     1. 複製する 1 つまたは複数のタスクを選択し、「**複製**」をクリックします。
     1. （オプション）「**取り消し**」をクリックして変更を元に戻し、タスクを複製しないようにします。
     1. （オプションおよび条件付き）以前に「**取り消し**」をクリックした場合は、「**やり直し**」をクリックして変更を保存し、タスクを複製します。

     1. 「**保存**」をクリックして変更を保存します。

        タスクは複製され、元のタスクと同じプロジェクトに追加されます。
