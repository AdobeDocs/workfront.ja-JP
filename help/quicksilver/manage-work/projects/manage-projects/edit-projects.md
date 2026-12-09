---
product-area: projects
navigation-topic: manage-projects
title: プロジェクトの編集
description: 必要に応じて、Adobe Workfront でプロジェクトを編集できます。 プロジェクトが計画ステータスの場合は、プロジェクトを編集するのが理想的です。 この記事では、権限がある場合に、プロジェクトを検索、検索、編集する方法について説明します。
author: Alina
feature: Work Management, Projects
role: User
exl-id: a6a1f178-189a-4c41-835b-7726081a2b49
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/MnBBlX0pGftQLRqy6tLxUpIezwXo9zPczxo65FpxneI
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
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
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
source-git-commit: 473ca817dc86415a268b95428abe20f34539c8c9
workflow-type: tm+mt
source-wordcount: '8298'
ht-degree: 86%
---
# プロジェクトの編集

<!--Audited: 07/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

<!--
<p>***Linked to many articles,</p>
<p>The Resource Pools part also duplicates in the "Working with Resource Pools" article </p>
<p>The Update Type section is also documented in Selecting the Project Update Type article</p>
<p>Keep the reference link to the other article that also documents the Update Type) </p>
<p>(NOTE 2: information described here also exists in these articles:</p>
<p>** Project Overview area</p>
<p>**Manage project Finance area</p>
<p>If you need to update just one field, check to see if that field is also listed there and update in both places.)</p>
</div>
-->

必要に応じて、Adobe Workfront でプロジェクトを編集できます。 ステータスが「進行中」に変わった後は、プロジェクトの編集は最小限に抑えることをお勧めします。これは、変更に関する通知がプロジェクトチーム全体に送信されて混乱が起こることを避けるためです。

プロジェクトが計画ステータスの場合は、プロジェクトを編集するのが理想的です。 プロジェクトチームについて詳しくは、[プロジェクトチームの概要](../../../manage-work/projects/planning-a-project/project-team-overview.md)を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>プロジェクトのシステムレベルの為替レートを設定し、プロジェクトの請求レートを保持するには、次の手順に従います。Workflow Ultimate</p>
      <p>その他すべての設定を編集するには：WorkfrontまたはWorkflow パッケージ</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td><p>標準</p> 
   <p>プラン</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>プロジェクトへのアクセスを編集</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td> 
     <p>プロジェクトに対して権限を管理</p> 
     </td> 
  </tr> 
 </tbody> 
</table>

* この表の詳細については、[Workfront ドキュメント &#x200B;](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)のアクセス要件を参照してください。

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
   <td role="rowheader">Adobe Workfront license*</td> 
   <td><p>New: Standard </p> 
   Or
   <p>Current: Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Projects</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> 
     <p>Manage permissions to a project </p> 
     </td> 
  </tr> 
 </tbody> 
</table>

*For more detail about the information in this table, see [Access requirements in Workfront documentation](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md).
-->

## プロジェクト編集の制限事項

プロジェクトを編集できない場合がある制限事項があります。

プロジェクトを編集する際は、次の点を考慮してください。

* 承認プロセス中のプロジェクトは、時刻の記録とステータスの変更以外、編集できません。
* 「完了」、「無効」、または「承認待ち」のステータスを持つプロジェクトにドキュメントやテンプレートを添付できるのは、Workfront 管理者またはグループ管理者がプロジェクト環境設定エリアでこの機能を有効にした場合のみです。 プロジェクト環境設定について詳しくは、[システム全体のプロジェクト環境設定の設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。
* 「無効」または「完了」のステータスのプロジェクトに関する次の情報のみを編集できます。

  * 既存の費用を変更します。
  * カスタムフォームを追加、削除、または編集します。

## プロジェクトを編集

プロジェクトを編集することで、プロジェクトの情報や設定、タスクやイシューを変更できます。

この記事で説明する一部の設定は、プロジェクトの作成元のテンプレート内の状態によって、デフォルトのステータスから変更される場合があります。

テンプレートの編集について詳しくは、[プロジェクトテンプレートを編集](../../../manage-work/projects/create-and-manage-templates/edit-templates.md)を参照してください。

テンプレートからプロジェクトを作成する方法について詳しくは、[テンプレートを使用したプロジェクトの作成](/help/quicksilver/manage-work/projects/create-projects/create-project-from-template.md)を参照してください。

{{step1-to-projects}}

1. （オプション）右上隅の「**自分が参加するプロジェクト**」または「**自分が所有するプロジェクト**」をクリックして、自分が所有者であるプロジェクト、またはプロジェクトチームの一員であるプロジェクトを表示します。

   ![自分のボタンでのプロジェクト &#x200B;](assets/projects-on-my-own-buttons-350x302.png)

   >[!NOTE]
   >
   >グループ管理者は、グループエリアとプロジェクトエリアで、グループのプロジェクトを表示および編集できます。 詳しくは、[グループのプロジェクトを作成および変更](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-projects.md)を参照してください。

1. 編集するプロジェクトの名前をクリックして、プロジェクトページを開きます。

1. （オプション）プロジェクトに関する限定的な情報を編集するには、左パネルの「**プロジェクト詳細**」をクリックします。 プロジェクトに関するすべての情報を編集する場合は、手順 5 に進みます。<!--accurate?!-->

   ![&#x200B; プロジェクトの詳細が拡張されました](assets/nwe-project-details-expanded-350x298.png)

   >[!NOTE]
   >
   >Workfront 管理者またはグループ管理者がレイアウトテンプレートを変更する方法によっては、プロジェクトの詳細エリアのフィールドが再配置されるか、表示されない場合があります。 詳しくは、[レイアウトテンプレートを使用した詳細ビューのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)を参照してください。

   「**詳細**」セクションの情報を編集するには、以下を行います。

   1. （オプション）右上隅の&#x200B;**すべて折りたたむ** アイコン ![すべてのアイコンを折りたたむ](assets/collapse-icon.png)をクリックして、すべての領域を折りたたみます。
   1. （オプションおよび条件付き）領域が折りたたまれたら、各領域の横にある&#x200B;**右向き矢印** ![右向き矢印](assets/right-pointing-arrow.png)をクリックして、編集する領域を展開します。 または、右上隅の&#x200B;**右向き矢印**&#x200B;をクリックして、すべての領域を展開します。

      「プロジェクトの詳細」タブでの情報の編集について詳しくは、次の記事を参照してください。

      * [プロジェクトの概要エリアで情報を管理](../../../manage-work/projects/manage-projects/understand-project-overview-area.md)
      * [プロジェクトの財務エリアでの情報の管理](../../../manage-work/projects/project-finances/manage-project-finance-area.md)

   1. （オプション）カスタムフォームを添付するには、「**カスタムフォームを追加**」フィールドにフォームの名前の入力を開始し、リストに表示されたらフォームを選択して、「**変更を保存**」をクリックします。
   1. （オプション）「**書き出し**」アイコン「![書き出しアイコン &#x200B;](assets/export.png)」をクリックして、概要およびカスタムフォーム情報をPDF ファイルに書き出してから、「**書き出し**」をクリックします。 次の中から選択します。

      * すべてを選択（1 つ以上のカスタムフォームが添付されている場合にのみ表示）
      * 概要
      * 1 つまたは複数のカスタムフォームの名前

      PDF ファイルがお使いのコンピューターにダウンロードされます。

      ![書き出しボタン付き問題の詳細の選択ボックス &#x200B;](assets/export-issue-details-selection-box-with-export-button-350x418.png)

      詳しくは、[カスタムフォームとオブジェクトの詳細を書き出す](../../../workfront-basics/work-with-custom-forms/export-custom-forms-details.md)を参照してください。

   「プロジェクトの詳細」セクションに表示されるフィールドについて詳しくは、次に説明するように、「プロジェクトを編集」ボックスでプロジェクトの編集を続けます。
1. プロジェクトに関するすべての情報を編集するには、プロジェクト名の横にある&#x200B;**詳細** メニュー![詳細メニュー](assets/qs-more-menu.png)をクリックし、**編集**&#x200B;をクリックします。

   または

   プロジェクトのリストから、1つまたは複数のプロジェクトを選択し、リストの上部にある&#x200B;**編集** アイコン ![編集アイコン &#x200B;](assets/edit-icon.png)をクリックします。

   プロジェクトを一括編集する方法について詳しくは、この記事の[プロジェクトの一括編集](#edit-projects-in-bulk)の節を参照してください。

   「**プロジェクトを編集**」ボックスが開きます。

   >[!IMPORTANT]
   >
   >「編集」オプションを表示するには、プロジェクトに対する管理権限が必要です。

   すべてのプロジェクトフィールドは、「プロジェクトを編集」ボックスで使用でき、左側のパネルに表示されるエリアでグループ化されます。

   >[!NOTE]
   >
   >Workfront 管理者またはグループ管理者がレイアウトテンプレートを変更する方法によっては、「プロジェクトを編集」ボックスの左側のパネルにあるエリアまたはこれらのエリアに表示されるフィールドが再配置されるか、表示されない場合があります。 詳しくは、[レイアウトテンプレートを使用して詳細ビューをカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)を参照してください。

1. （オプション）「**その他**」メニューから「**編集**」をクリックした場合は、左パネルに一覧表示される次のエリアの情報を更新します。

   * [プロジェクト名](#project-name)
   * [概要](#overview)
   * [カスタムフォーム](#custom-forms)
   * [財務](#finance)
   * [プロジェクト設定](#project-settings)
   * [タスク設定](#task-settings)
   * [イシュー設定](#issue-settings)
   * [アクセス](#access)
   * [コメント](#comment)


   >[!NOTE]
   >
   >Workfront 管理者がレイアウトテンプレートを設定する方法によっては、「プロジェクトを編集」ボックスのセクションとフィールドが環境によって異なる場合があります。 詳しくは、[レイアウトテンプレートを使用して詳細ビューをカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)を参照してください。

### プロジェクト名 {#project-name}

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルの「**プロジェクト名**」をクリックします。

   ![&#x200B; プロジェクトを編集ボックス内のプロジェクト名領域](assets/nwe-project-name-in-edit-project-box-350x125.png)

1. プロジェクトの名前を更新します。

   プロジェクトを一括編集する際には、プロジェクト名を編集できません。

### 概要 {#overview}

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルにある「**承認**」をクリックします。

   ![&#x200B; プロジェクト編集ボックスの概要エリア &#x200B;](assets/nwe-overview-in-edit-project-box-350x172.png)

1. プロジェクトに関する次の情報を更新します。

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
         <td role="rowheader"><strong>説明</strong> </td> 
         <td> <p>プロジェクトに関する追加情報を追加します。</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>ステータス</strong> </td> 
         <td> <p>プロジェクトのステータスを選択します。 すべてのタスクとイシューが完了する前に、プロジェクトを「完了」とマークすることはできません。 プロジェクトのステータスについて詳しくは、<a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/project-statuses.md" class="MCXref xref">システムプロジェクトステータスのリストにアクセス</a>を参照してください。</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>優先度</strong> </td> 
         <td> <p> <p>これは、プロジェクトに優先順位を付けるための単なる視覚的なフラグです。</p> <p>Workfront 管理者が選択したプロジェクト設定に応じて、優先順位の名前が異なる場合があります。 優先順位の編集について詳しくは、<a href="../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md" class="MCXref xref">優先順位を作成およびカスタマイズ</a>を参照してください。</p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>URL</strong> </td> 
         <td> <p>このプロジェクトに関する情報に関連する web リンクを指定します。</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>状況タイプ</strong> </td> 
         <td> <p>次の状況タイプの中から選択します。 
         <ul> 
         <li><strong>手動：</strong>プロジェクト所有者が、手動でプロジェクトに状況を設定します。</li> 
         <li><strong>進捗状況ステータス：</strong> Workfront は、クリティカルパス上のタスクの進捗状況ステータスに基づいて、状況を自動的に設定します。 進捗状況ステータスについて詳しくは、<a href="../../../manage-work/tasks/task-information/task-progress-status.md" class="MCXref xref">タスクの進捗状況ステータスの概要</a>を参照してください。</li> 
         </ul><p>Workfront 管理者<span>またはグループ管理者</span>は、自身のシステム<span>またはグループ</span>について、プロジェクトの状況に対するデフォルトの計算方法を選択します。 プロジェクトのデフォルトの設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境の設定</a>を参照してください。 </p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>状況</strong> </td> 
         <td> <p> <p>（「<strong>状況タイプ</strong>」で「<strong>手動</strong>」を選択した後にのみ表示）：プロジェクトの進行状況を示す「状況」を選択します。 </p> <p>プロジェクト状況を自動または手動で設定する方法について詳しくは、<a href="../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md" class="MCXref xref">プロジェクト状況と状況タイプの概要</a>を参照してください。</p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>スケジュールモード</strong> </td> 
         <td> <p>プロジェクトを「開始日」からスケジュールするか、「完了日」からスケジュールするかを指定します。 この選択により、プロジェクト上のタスクの予定日が決まります。 
         <ul> 
         <li><strong>開始日</strong>：プロジェクトの最初のタスクには、デフォルトでプロジェクトと同じ計画開始日が設定されます。 タスクの計画開始日について詳しくは、<a href="../../../manage-work/tasks/task-information/task-planned-start-date.md" class="MCXref xref">タスクの計画開始日の概要</a>を参照してください。 プロジェクトタイムラインは開始日から計算され、プロジェクトの完了日は、すべてのタスクの期間に基づいてシステムによって計算されます。 </li> 
         <li><strong>完了日</strong>：プロジェクトの最後のタスクの完了予定日は、プロジェクトと同じ日付になります。 プロジェクトタイムラインは、プロジェクトの完了日から計算され、プロジェクトの開始日は、プロジェクトの完了日からすべてのタスクの期間を引くことで、システムによって計算されます。 </li> 
         </ul><p>Workfront 管理者<span>またはグループ管理者は</span>システムまたはグループのデフォルトのスケジュールモード設定を選択します。 プロジェクトのデフォルトの設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境設定の指定</a>を参照してください。</p></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>計画開始日時</strong> </td> 
         <td> <p> <p>「<strong>開始日からスケジュール</strong>」を選択する際に日付を指定します。 <br></p> <p>「<strong>完了日からスケジュール</strong>」を選択した場合、これは読み取り専用フィールドになります。<br></p> </p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>計画完了日時</strong> </td> 
         <td> <p>「<strong>完了日からスケジュール</strong>」を選択する際に日付を指定します。 </p> <p><strong>開始日からのスケジュール</strong>」を選択した場合、これは読み取り専用フィールドになります。<br></p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>ポートフォリオ</strong></td> 
      <td>プロジェクトが属するポートフォリオを示します。 ドロップダウンリストに表示される前に、まずポートフォリオを作成する必要があります。 プロジェクトに関連付けることができるのは、アクティブなポートフォリオのみです。 ポートフォリオの作成について詳しくは、<a href="../../../manage-work/portfolios/create-and-manage-portfolios/create-portfolios.md" class="MCXref xref">ポートフォリオの作成</a>を参照してください。
      <p><b>メモ</b></p>
      <ul>
      <li>プロジェクトにポートフォリオを追加または削除するには、ポートフォリオの管理権限が必要です。</li>
      <li>従来のWorkfront ストレージとAdobe クラウドストレージの両方を使用している場合は、同じストレージモデルを使用するプロジェクト間でタスクを移動またはコピーできます。 また、従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクを移動またはコピーすることもできます。 Adobe クラウドストレージプロジェクトから従来のWorkfront ストレージプロジェクトにタスクを移動またはコピーすることはできません。 詳しくは、<a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md">Adobe クラウドストレージ </a>の<a href="/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability"> オブジェクトポータビリティ </a>を参照してください。</li>
      <li>レガシーストレージプロジェクトをAdobe クラウドストレージポートフォリオまたはプログラムに移行したり、Adobe クラウドストレージプロジェクトをレガシーポートフォリオまたはプログラムに移行したりすることはできません。</li>
      </ul> <p>Workfront インスタンスには、両方の種類のドキュメントストレージがない可能性があります。</p>
      詳しくは、<a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md"> プロジェクトおよび関連オブジェクトのドキュメント管理の概要</a>を参照してください。 
      </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>プログラム</strong></td> 
         <td> <p>プロジェクトのポートフォリオを選択した場合は、プロジェクトのプログラムを指定します。 一部のポートフォリオにはプログラムがない可能性があります。 このドロップダウンリストに表示される前に、最初にプログラムを作成する必要があります。 プロジェクトに関連付けることができるのは、アクティブなプログラムのみです。 </p> <p>プログラムの作成の詳細については、<a href="../../../manage-work/portfolios/create-and-manage-programs/create-program.md" class="MCXref xref">プログラムの作成</a>を参照してください。</p> 
      <p><b>メモ</b></p>
      <ul>
      <li>プロジェクトにプログラムを追加または削除するには、プログラムの管理権限が必要です。</li>
      <li>組織でWorkfrontとAdobe クラウドストレージの両方をドキュメントに使用している場合、従来のWorkfront ストレージプロジェクトをAdobe クラウドストレージプログラムに関連付けることはできません。 その逆も同じです。 Workfront インスタンスには、両方の種類のドキュメントストレージがない可能性があります。 プログラムは、属するポートフォリオからストレージタイプを継承します。 </li></ul>

   詳しくは、<a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md"> プロジェクトおよび関連オブジェクトのドキュメント管理の概要</a>を参照してください。

   </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>グループ</strong></td> 
         <td> <p> <p>プロジェクトに関連付けられているグループの名前を指定します。 </p>必須フィールドです。 グループに関連付けられていないプロジェクトを持つことはできません。 </p> <p>適切なグループを選択していることを確認するには、グループにポインタを合わせて、その横に表示される情報アイコン <img src="assets/info-icon.png"> をクリックします。 グループの上位のグループの階層や管理者など、グループに関する情報が一覧表示されるツールチップが表示されます。</p> 別のグループを指定しない限り、デフォルトでは、次のグループの 1 つがプロジェクトの作成時に自動的にプロジェクトに関連付けられます。</p> 
         <ul> 
         <li> <p><span>プロジェクトをプロジェクト領域から作成すると、プロジェクト作成者のホームグループがプロジェクトに関連付けられます。</span> </p> <p>これは、ポートフォリオまたはプログラムの「プロジェクト」セクションからプロジェクトを作成した場合にも当てはまります。</p> </li> 
         <li> <p>設定領域のグループのメインページからプロジェクトを作成すると、そのグループがプロジェクトに関連付けられます。</p> </li> 
         </ul> </p> <p> <img src="assets/group-details-widget-350x351.png" style="width: 350;height: 351;"> </p> 
         <p><b>メモ</b></p>
         <ul>
         <li><p>プロジェクト、またはそのタスクやイシューがグループレベルのカスタムステータスに関連付けられている場合は、プロジェクトのグループを変更すると、新しいグループに合わせてプロジェクト、タスク、またはイシューのステータスが変更されます。</p></li>
         <li><p>グループレベルのカスタムステータスを使用して、プロジェクト、またはそのタスクまたはイシューが既にグループレベルの承認プロセスに関連付けられている場合、グループを変更すると、前のグループの承認ステータスとシステムレベルの承認ステータスが競合する可能性があります。</p>
         <p>グループを更新する前に、プロジェクト、そのタスクやイシューに対するグループレベルの承認プロセスの削除を検討してください。</p>
         <p>グループレベルの承認プロセスの作成について詳しくは、<a href="../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-groups-approval-processes.md" class="MCXref xref">グループレベルの承認プロセス</a>を参照してください。</p>
         <p>グループレベルのカスタムステータスの作成について詳しくは、<a href="../../../administration-and-setup/manage-groups/manage-group-statuses/create-or-edit-a-group-status.md" class="MCXref xref">グループのステータスの作成または編集</a>を参照してください。</p></li></ul> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>会社</strong> </td> 
         <td> <p>プロジェクトに関連付けられている会社を指定します。 会社をプロジェクトに関連付ける前に、会社を作成する必要があります。 プロジェクトに関連付けることができるのは、アクティブな会社のみです。 会社の作成について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/organizational-setup/create-and-edit-companies.md" class="MCXref xref">会社の作成と編集</a>を参照してください。</p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>プロジェクト所有者</strong> </td> 
         <td> <p>プロジェクトに追加するユーザーの名前の入力を開始し、リストに表示されたらそのユーザーを選択します。 ユーザーはプロジェクトチームに追加され、プロジェクトに対する管理権限が自動的に付与されます。 プロジェクト所有者として指定されるユーザーは、Workfront のアクティブなユーザーである必要があります。</p>
         </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>プロジェクトスポンサー</strong> </td> 
         <td> <p>プロジェクトに追加するユーザーの名前の入力を開始し、リストに表示されたらそのユーザーを選択します。 ユーザーはプロジェクトチームに追加され、プロジェクトに対する表示権限が自動的に付与されます。 プロジェクトスポンサーとして指定されるユーザーは、Workfront のアクティブなユーザーである必要があります。<br></p> </td> 
      </tr> 
      <tr> 
         <td role="rowheader"><strong>リソース管理者</strong> </td> 
         <td> <p> プロジェクトに追加するユーザーの名前の入力を開始し、リストに表示されたらそのユーザーを選択します。 ユーザーはプロジェクトチームに追加され、プロジェクトに対する管理権限が自動的に付与され、プロジェクトのタスクやイシューにリソースを割り当てることができます。 ユーザーが「リソースマネージャー」フィールドから削除された場合でも、プロジェクトに対する管理権限は維持されます。 複数のリソースマネージャーを指定できます。<br></p> </td> 
      </tr>

   <tr> 
         <td role="rowheader"><strong>変換済みイシューの発信元</strong> </td> 
         <td> <p> デフォルトでは、このフィールドには、プロジェクトの変換元となったイシューを作成したユーザー名が自動的に入力されます。 この名前は、Workfront の他のユーザー名で更新できます。 <br></p> </td> 
      </tr>

   </tbody> 
      </table>

   >[!TIP]
   >
   >「プロジェクト所有者」、「プロジェクトスポンサー」、「リソースマネージャー」の各フィールドを更新する際には、アバター、ユーザーの主要な役割またはメールアドレスに注意して、同じ名前のユーザーを区別します。
   >
   >ユーザーを追加したときに表示するには、少なくとも 1 つの担当業務に関連付ける必要があります。
   >
   >ユーザーがユーザーのメールを表示するには、アクセスレベルで、連絡情報の表示の設定を有効にしておく必要があります。 詳しくは、[ユーザーへのアクセス権の付与](../../../administration-and-setup/add-users/configure-and-grant-access/grant-access-other-users.md)を参照してください。

1. （オプション）変更する情報に応じて、以降のセクションの編集を続けます

   または

   「**保存**」をクリックします。

### カスタムフォーム {#custom-forms}

アクセスレベルとプロジェクトに対する権限によって、次のシナリオが考えられます。

* プロジェクトに対するカスタムフォームの編集権限がない場合は、添付されたカスタムフォームのフィールドを編集できません。 プロジェクトに添付されたカスタムフォームのフィールドの表示のみが許可されています。
* カスタムフォームのセクションに対する表示（編集ではない）アクセス権が付与されている場合、そのセクションのフィールドを編集することはできません。
* プロジェクトに添付されているカスタムフォームのいずれかのセクションにアクセスできない場合、そのセクションは「プロジェクトを編集」ボックスに表示されません。

複数のプロジェクトを選択して一括編集する際には、次のシナリオが考えられます。

* 選択した 1 つ以上のプロジェクトに対するカスタムフォームの編集権限がない場合は、添付されたカスタムフォームのフィールドを編集できません。 添付されたカスタムフォームのフィールドの表示のみが許可されています。
* カスタムフォームのセクションに対する表示（編集ではない）アクセス権が付与されている場合、そのセクションのフィールドを編集することはできません。 そのセクションのフィールドの表示のみが許可されています。
* 1 つ以上のプロジェクトに添付されているカスタムフォームのいずれかのセクションにアクセスできない場合、そのセクションは「プロジェクトを編集」ボックスに表示されません。
* すべてのプロジェクトに添付されているカスタムフォームのいずれかに必須フィールドがあり、実際に編集せずに 1 つのフィールドを選択した場合は、選択したプロジェクトを保存する前にそのフィールドに加えた変更を破棄するか、フィールドに情報を追加する必要があります。 必須フィールドを 1 つも選択しない場合は、必須フィールドが空白でも選択したプロジェクトを保存できます。

カスタムフォームへのアクセスについて詳しくは、次の記事を参照してください。

* [カスタムフォームを共有](../../../administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)
* [フォームの整理とプレビュー](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/organize-a-form.md)

プロジェクト編集時にカスタムフォームの情報を編集するには、次の手順に従います。

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左パネルで「**カスタムフォーム**」をクリックします。

   ![&#x200B; プロジェクトを編集ボックス内のカスタムフォーム &#x200B;](assets/nwe-custom-forms-in-edit-project-box-350x170.png)

1. 「**カスタムフォームを追加**」ボックスをクリックし、リストからフォームを選択してプロジェクトに添付します。 デフォルトでは、最初の 40 個のフォームがアルファベット順に表示されます。 リストにフォームが表示されない場合は、名前の入力を開始し、リストに表示されたら選択します。

   >[!NOTE]
   >
   >このフィールドでカスタムフォームを選択できるようにするには、まずカスタムフォームを作成する必要があります。 アクティブなカスタムフォームのみがリストに表示されます。 カスタムフォームの作成について詳しくは、[&#x200B; カスタムフォームの作成](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)を参照してください。 1 つのプロジェクトには、最大 10 個のカスタムフォームを追加できます。


1. （条件付き）カスタムフォームをプロジェクトに添付した場合は、フォーム上の任意のフィールドを編集します。 プロジェクトを保存する前に、すべての必須フィールドを指定する必要があります。
1. （オプション）削除するにはカスタムフォーム名の右側にある **X アイコン**、「**削除**」の順にクリックします。
1. （オプション）変更する情報に応じて、以降のセクションの編集を続けます

   または

   「**保存**」をクリックします。

### 財務 {#finance}

アクセスレベルとプロジェクトに対する権限によって、次のシナリオが考えられます。

* プロジェクトに対する財務データの表示アクセス権と一般財務の表示アクセス権がある場合は、「財務」セクションのフィールドのみを表示できます。 このセクションのフィールドは編集できません。
* プロジェクトに対して財務データへの編集アクセス権および一般財務の編集権限がある場合は、この節のフィールドを更新できます。

複数のプロジェクトを選択して一括編集する場合、次のシナリオが考えられます。

* （一般財務を編集ではなく）一般財務を表示する権限を持つプロジェクトを少なくとも1つ選択した場合、選択したすべてのプロジェクトに対してこのセクションのフィールドのみを表示できます。 「財務」セクションのフィールドは一括編集できません。
* 財務権限を持たないプロジェクトを 1 つ以上選択した場合、このセクションは表示されません。

財務エリアのフィールドを編集する手順は、次のとおりです。

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルで「**財務**」をクリックします。

   ![&#x200B; プロジェクト編集ボックス内の財務領域](assets/edit-project-finance-section.png)

1. プロジェクトの次の財務情報を更新します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr>
      <td><strong>システムの日付の実効為替レートを使用</strong></td>
      <td><p>Selectこのオプションを使用すると、常にシステムレベルの日付有効な為替レートを使用し、プロジェクトでの為替レートの上書きを防ぐことができます。</p><p>為替レートについて詳しくは、<a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">為替レートの設定</a>を参照してください。 </p></td> 
     </tr>
     <tr><td><strong>為替レートの日付</strong></td>
     <td><p>システムから日付有効な為替レートを使用するオプションを選択する場合は、日付も選択する必要があります。 この日付は、予定コストと収益の為替レートを定義するために使用されます。</p><p>例えば、為替レート日付が2月12日の場合、Workfrontは、他の日付で予定作業が発生した場合でも、2月12日のシステムレベルの為替レートを予定原価および収益通貨コンバージョンに使用します。</p><p>実際のコストと収益の場合、時間が記録された日付の為替レートが使用されます。</p></td>
     </tr>
     <tr>
      <td><strong>プロジェクト請求レート情報を保持</strong></td>
      <td><p>このオプションを有効にすると、すべての割り当て請求レートは、請求階層から適用できる最も高いレートに永続的に固定されます。 これは1回限りの選択であり、プロジェクトに割り当てまたは時間が設定されている場合は、このオプションを無効にすることはできません。 保存後は、プロジェクトの任意の場所で割り当て請求率を変更、編集、または上書きすることはできません。</p></td>
     </tr>
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>通貨</strong> </td> 
      <td> <p>システムのデフォルトの通貨と異なる場合は、プロジェクトの通貨を指定します。 プロジェクトにすでに財務情報がある場合、プロジェクトの通貨を変更することはできません。 システムにデフォルトの通貨のみが存在する場合、このフィールドは表示されません。 </p> <p>通貨について詳しくは、<a href="../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md" class="MCXref xref">為替レートを設定</a>を参照してください。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>予算</strong> </td> 
      <td> プロジェクトの予算を指定します。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>パフォーマンスインデックスメソッド</strong> </td> 
      <td> <p>「<b>時間ベース</b>」または「<b>コストベース</b>」を選択して（コスト効率指数や推定された実際のコストなど）、プロジェクトの出来高指標が時間とコストのどちらを使用して計算されるかを示します。 </p> <p>パフォーマンスインデックスメソッドについて詳しくは、<a href="../../../manage-work/projects/project-finances/set-pim.md" class="MCXref xref">パフォーマンスインデックスメソッド（PIM）を設定</a>を参照してください。 </p> <p>Workfront 管理者<span>またはグループ管理者</span>は、システムまたはグループのデフォルトのパフォーマンスインデックスメソッド設定を選択します。 プロジェクトのデフォルトの設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境設定を指定</a>を参照してください。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>完成時総コスト見積り</strong> </td> 
      <td> <p> <p>Workfront が完了時の見積もり（EAC）を計算する方法を指定します。 </p>
      次のオプションから選択します。 
      <ul><li><b>プロジェクトレベルで計算</b></li>
      <li><b>タスク／サブタスクからロールアップ</b></li> </ul>
      <p>完了時の見積もりの計算方法について詳しくは、<a href="../../../manage-work/projects/project-finances/calculate-eac.md" class="MCXref xref">完了時の見積もり（EAC）を計算</a>を参照してください。</p> <p>Workfront またはグループ管理者が、システムまたはグループのデフォルトの完了時の見積もり設定を選択します。 プロジェクトのデフォルトの設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境設定を指定</a>を参照してください。</p> </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>予定利益</strong> </td> 
      <td> <p>プロジェクトの予定利益がどのようなものであるかを見積もります。 これは、プロジェクトのビジネスケースとポートフォリオオプティマイザーで使用されます。 プロジェクトの予定利益について詳しくは、<a href="../../../manage-work/projects/project-finances/project-planned-benefit.md" class="MCXref xref">プロジェクトの予定利益の概要</a>を参照してください。 プロジェクトの正味価値が計算される際には、プロジェクトの予定利益が考慮されます。 </p> <p>詳しくは、「<a href="../../../manage-work/portfolios/portfolio-optimizer/manage-projects-in-portfolio-optimizer.md" class="MCXref xref">Portfolio Optimizerでのプロジェクトの管理：記事インデックス </a>」を参照してください。<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>実際の利益</strong> </td> 
      <td> <p>プロジェクトの実際の利益を見積もります。 これは、このプロジェクトが完了した後に企業や部門が得る利益を表す通貨金額です。 </p> </td> 
     </tr> 
      <tr> 
      <td role="rowheader"><strong>固定コスト</strong> </td> 
      <td> <p>プロジェクトの固定コストを指定します。 これは、プロジェクトの時間に基づく労力コストと、プロジェクトの費用の額に基づく経費コストとは異なります。 プロジェクトの固定コストは、プロジェクトの正味値を計算する際に考慮され、予算計上コストに含まれます。<br></p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>固定収益</strong> </td> 
      <td> <p>プロジェクトの固定収益を指定します。<br></p> </td> 
     </tr> 
    </tbody> 
   </table>

1. （オプション）変更する情報に応じて、以降のセクションを引き続き編集します。

   または

   「**保存**」をクリックします。

### プロジェクト設定 {#project-settings}

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルで「**プロジェクト設定**」をクリックします。

   ![&#x200B; プロジェクト編集ボックスのプロジェクト設定領域](assets/nwe-project-settings-in-edit-project-box-350x380.png)

1. 次の情報を更新します。

   <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
      <tr> 
      <td role="rowheader"><strong>マイルストーンパス</strong> </td> 
       <td> <p>プロジェクトのマイルストーンパスを選択します。 アクティブなマイルストーンパスのみがリストに表示されます。</p> <p>マイルストーンパスについて詳しくは、<a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-milestone-path.md" class="MCXref xref">マイルストーンパスを作成</a>を参照してください。</p> </td> 
      </tr> 
      <tr> 
      <td role="rowheader"><strong>完了モード</strong> </td> 
      <td> <p>プロジェクトを「完了」としてマークする方法を制御します。 次のオプションから選択します。 
       <ul> 
       <li><p><strong>自動</strong>：すべてのタスクとイシューが完了すると、プロジェクトは「完了」とマークされます。</p><p>タスクが完了したときに、プロジェクトのステータスが「現在」になった場合にのみ、プロジェクトのステータスが「完了」に自動的に変更されます。 </p></li> 
       <li><strong>手動</strong>：すべてのタスクとイシューが完了したら、プロジェクトの「完了」のステータスを手動で選択する必要があります。</li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>概要完了モード</strong></td> 
       <td> <p>親タスクを「完了」としてマークする方法を制御します。 次のオプションから選択します。 
       <ul> 
       <li><strong>自動</strong>：親タスクは「完了」とマークされ、子タスクが完了し、子タスクの完了率が更新されると、親タスクの完了率が自動的に更新されます。 </li> 
       <li><strong>手動</strong>：子タスクに加えられた変更に関係なく、完了率と親タスクのステータスを手動で更新する必要があります。 これにより、サブタスクが未完了の場合でも、親タスクに完了のマークを付けることができます。 </li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>更新タイプ</strong></td> 
       <td> <p>プロジェクトタイムラインに対して行った変更を、プロジェクトまたは親タスクに保存するタイミングを制御します。 例えば、プロジェクトトリガーに対する次の変更や、プロジェクトのタイムラインへの更新があります。 
       <ul> 
       <li>タスクの日付を更新</li> 
       <li>タスクの先行関係を変更</li> 
       <li><p>親子関係を変更し、タスクの制約や期間タイプを変更するだけでなく、割り当てを追加または削除します。</p><p>タスクが更新されると、その親オブジェクト（親タスクまたはプロジェクト）が更新タイプで指定された時間に更新されます。 </p><p>更新タイプで「自動・変更時」または「変更時のみ」を選択し、変更直後に親オブジェクトが更新されない場合は、ページを更新します。</p><p>次のオプションから選択します。 </p><p>- <strong>自動および変更時</strong>（デフォルト設定）：プロジェクトのタイムラインは、プロジェクト内またはプロジェクトが依存する別のプロジェクト内で変更が発生するたびに更新されます（変更時）。 また、プロジェクトのタイムラインは毎晩更新されます（自動）。</p><p>プロジェクトが常に最新であることが保証されるため、このフィールドではこの設定が推奨されています。</p><p>タイムラインの再計算をトリガーするアクションをタスクまたはプロジェクトに対して実行すると、利用可能なすべての日付がすぐに表示され、作業を続行できます。 タスクが 100 を超えるプロジェクトでは、再計算に時間がかかる日付が疑問符で短時間（1 から 5 秒、大きなプロジェクトの場合は最大 1 分）のみ表示されます。 これは、再計算がまだ完了しておらず、日付が変更される可能性があることを示しています。</p><p>- <strong>変更時のみ</strong>：プロジェクトのタイムラインは、プロジェクト内またはプロジェクトが依存する別のプロジェクト内で変更が発生するたびに更新されます。 プロジェクト内、またはタイムラインが依存する他のプロジェクト内で変更がほとんど発生しない場合は、このオプションを選択できます。</p><p>- <strong>自動のみ</strong>：プロジェクトのタイムラインは毎晩更新され、変更が加えられた直後には更新されません。</p><p>プロジェクト内、またはタイムラインが依存する他のプロジェクト内で毎日多くの変更が発生する場合は、このオプションを選択できます。 ただし、変更を加えてもプロジェクトがすぐに更新されないので、この設定を選択した場合は注意が必要です。</p><p>- <strong>手動のみ</strong>：プロジェクトのタイムラインは、「タイムラインを再計算」オプションを選択した場合にのみ更新されます。 プロジェクトタイムラインを手動で再計算する方法について詳しくは、<a href="../../../manage-work/projects/manage-projects/recalculate-project-timeline.md" class="MCXref xref">プロジェクトタイムラインの再計算</a>を参照してください。 </p><p>プロジェクトに一度に多くの変更を加え、個々を変更した後ではなくすべての変更が行われた後でタイムラインの再計算を実行する場合は、このオプションを選択できます。</p></li> 
       </ul></p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>スケジュール</strong> </td> 
       <td> <p>プロジェクトのスケジュールを選択します。 これは、プロジェクトで作業しているほとんどの人に割り当てられているスケジュールと同じである必要があります。 スケジュールをプロジェクトまたはユーザーに割り当てるには、事前にスケジュールを作成する必要があります。 システムでカスタムスケジュールを作成していない場合は、デフォルトのスケジュールが選択されます。</p> <p>スケジュールの作成について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md" class="MCXref xref">スケジュールを作成</a>を参照してください。 </p> </td> 
       </tr> 
       <tr> 
       <td role="rowheader"><strong>ユーザーの休暇</strong> </td> 
       <td> <p>タスクのプライマリ担当者の休暇によって、そのプロジェクトのタスクの予定日を調整するかどうかを指定します。 </p><p>Workfront 管理者<span>またはグループ管理者</span>は、システム<span>またはグループ</span>のこの設定でデフォルトを選択します。 プロジェクトのデフォルト設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境設定を指定</a>を参照してください。 </p><p>次のオプションから選択：<br>- <strong>タスク継続期間中のユーザーの休暇を考慮する</strong>：このオプションを選択すると、タスクの期間中に休暇が発生した場合、タスクのプライマリ担当者の休暇に応じてタスクの予定日が調整されます。 </p><p>例えば、「できるだけ早く」という制約が設定されたタスクが 6月1日に開始、6月3日に完了とスケジュールされており、6月2日にプライマリ担当者の休暇がマークされている場合、この選択が有効になっていると、タスクの予定日は 6月1日から 6月4日に調整されます。 タスクの制約に応じて、次のシナリオが考えられます。 </p> 
       <ul> 
       <li>開始日からの予定に関連するタスクの制約（できるだけ早く、最も早い空き時間、指定日以後に開始、指定日までに開始、指定日に開始）の場合、予定開始日は変更されませんが、予定完了日は変更されます。</li> 
       <li>完了日からの予定に関連するタスクの制約（できるだけ遅く、最も遅い空き時間、これよりも早く終了しない、これよりも遅く終了しない、指定日に終了）の場合、予定完了日は変更されませんが、予定開始日は変更されます。</li> 
       <li>固定日付の制約があるタスクの場合は、予定開始日も完了日も変更されません。 </li> 
       </ul><p>この設定を選択しても、タスクの期間は変わりません。 タスクの制約に応じて、予定日のみが変更されます。 タスクの制約について詳しくは、<a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">タスクの制約の概要</a>を参照してください。 </p><p>- <strong>タスク期間中のユーザーの休暇を無視する</strong>：このオプションを選択すると、タスクのプライマリ担当者がタスクの期間中に休暇を取った場合でも、プロジェクトのタスクの予定日は当初の計画どおりに保持されます。 </p><p>この設定のオプションを選択する際は、次の点に注意してください。</p> 
       <ul> 
       <li><p>新しいプロジェクトに対するこの設定のデフォルトのオプションは、システムレベルのプロジェクト環境設定と同じです。 </p><p>システムレベルでのプロジェクト環境設定について詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md" class="MCXref xref">システム全体のプロジェクト環境設定の指定</a>を参照してください。 </p></li> 
       <li>テンプレートを既存のプロジェクトに添付すると、プロジェクトの設定がテンプレートの設定と一致するように更新されます。 </li> 
       <li><p>Workfront はタスクの制約値に従って、調整する予定タスクの日付を決定します。 制約値によっては、予定開始日と予定完了日のいずれか、またはその両方が影響を受ける可能性がありますが、変更されないこともあります。 例えば、タスクに固定日付の制約があると、<strong>タスク継続期間中のユーザーの休暇を考慮する</strong>が選択されていても、プライマリ担当者が休暇をとった場合に日付が調整されません。 </p></li> 
       </ul></td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>リソースの標準化モード</strong> </td> 
       <td> <p> <p>次のオプションから選択します。</p> <p>- <strong>手動</strong>：リソースを手動でレベル設定する必要があります（これはデフォルト設定です）。</p> <p>- <strong>自動</strong>：Workfront がリソースをレベル設定します。</p> <p>リソースのレベル設定について詳しくは、<a href="../../../manage-work/gantt-chart/use-the-gantt-chart/level-resources-in-gantt.md" class="MCXref xref">ガントチャートでのリソースのレベル設定</a>を参照してください。</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>リスク</strong> </td> 
       <td> <p> <p>プロジェクトのリスクのレベルを定義します。 リスクは、プロジェクトの危険性を示す指標に過ぎません。 リスクのレベルに基づいて、プロジェクトに優先順位を付けて実行できます。</p> <p> <p>次のリスクレベルから選択することを検討してください。</p> <p>- 極低</p> <p>- 低</p> <p>- 中</p> <p>- 高</p> <p>- 極高</p> <p>ここで示すリスクのレベルはカスタマイズできません。</p> <p>これらは、プロジェクトの存続期間中に発生する可能性があり、プロジェクトの「リスク」タブまたはビジネスケースに記録する必要がある潜在的なリスクとは関係ありません。 潜在的なプロジェクトのリスクについて詳しくは、<a href="../../../administration-and-setup/set-up-workfront/configure-system-defaults/edit-create-risk-types.md" class="MCXref xref">リスクタイプを編集および作成</a>を参照してください。 </p> </p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>リソースプール</strong> </td> 
       <td> <p> <p>プロジェクトに関連付けられたリソースプールを指定します。 リソースプールとは、プロジェクトの完了に同時に必要なユーザーのコレクションで、リソースプランナーでプロジェクトの予算を立てることができます。 リソースプールについて詳しくは、<a href="../../../resource-mgmt/resource-planning/resource-pools/work-with-resource-pools.md" class="MCXref xref">リソースプールの概要</a>を参照してください。 </p> <p>プロジェクトを一括で編集すると、選択したすべてのプロジェクトに共通のリソースプールのみがこのフィールドに表示されます。 選択したプロジェクトに共有のリソースプールがない場合、このフィールドは空になります。 ここで指定したリソースプールは、プロジェクトの個々のリソースプールを上書きします。</p> </p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"> <strong>会社レベルでの請求レートによるプロジェクトレベルの請求レートの上書きを許可</strong></td> 
       <td>このオプションを選択すると、会社レベルの請求レートが請求済みとしてマークされていない限り、過去の担当業務の請求レートを上書きできるようになります。 このオプションを有効にすると、請求済みとしてマークされていない限り、過去の担当業務のレートが上書きされます。 <br>詳しくは、<a href="../../../manage-work/projects/project-finances/override-project-level-with-company-level-billing-rates.md" class="MCXref xref">プロジェクトレベルの請求料金を会社レベルの請求レートで上書き</a>を参照してください。</td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>プロジェクト時間の承認</strong></td> 
       <td> <p> このオプションを選択すると、プロジェクト所有者がプロジェクトにログオンした時間を承認する必要があります。 請求記録を使用している場合、このオプションを選択すると、プロジェクトで承認された時間のみが請求記録の請求可能時間として表示されます。 プロジェクトの承認時間は、タイムシートの承認とは無関係です。 </p> <p>プロジェクトで時間を承認する必要がある場合については詳しくは、<a href="../../../manage-work/projects/manage-projects/require-time-approval-for-projects.md" class="MCXref xref">プロジェクトの承認に要する時間</a>を参照してください。</p> </td> 
      </tr> 
      <tr> 
       <td role="rowheader"><strong>時間タイプをフィルター</strong>および</span><strong>時間タイプ</strong></td> 
       <td> <p> <p>次のオプションから選択します。</p> 
       <ul> 
       <li> <p>「<strong>いいえ</strong>」を選択して、プロジェクトでプロジェクト固有の時間タイプをすべて使用できるようにします。 （これはデフォルトの選択です）</p> <p>または</p> </li> 
       <li>「<strong>はい</strong>」を選択してプロジェクト固有の時間タイプのサブセットのみをプロジェクトで使用できるようにして、使用できる時間タイプを「<b>時間タイプ</b>」フィールドから選択します。</li> 
       <p><b>ヒント</b></p>
       <p>「<b>いいえ</b>」を選択すると、「<b>時間タイプ</b>」フィールドは編集できません。</p> 
       <p>このオプションを選択した場合は、選択した時間タイプのみが、プロジェクト（またはプロジェクト内のタスクやイシュー）の時間を記録する際に選択できるようになります。 1 つ以上の時間タイプを選択する必要があります。このオプションを選択し、時間タイプを選択しない場合、すべての時間タイプがプロジェクトで使用可能になります。</p> </ul>

   <p>ユーザーがプロジェクトでこれらの時間タイプのオプションを表示するには、個人ユーザーレベルで同じ時間タイプの選択を行う必要があります。 ユーザーレベルで時間タイプを定義する方法について詳しくは、<a href="../../../timesheets/create-and-manage-timesheets/log-time.md" class="MCXref xref">時間を記録</a>を参照してください。 </p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>リマインダ通知</strong> </td> 
       <td> <p> <p>プロジェクトに関連付ける「リマインダー通知」を選択します。 プロジェクトの編集中にこのフィールドを表示するには、プロジェクトのリマインダー通知を設定する必要があります。 リマインダー通知の設定について詳しくは、<a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md"><a href="../../../administration-and-setup/manage-workfront/emails/set-up-reminder-notifications.md" class="MCXref xref">リマインダー通知を設定</a>を参照してください。</a></p> </p> </td> 
      </tr> 
      <tr data-mc-conditions=""> 
       <td role="rowheader"><strong>承認プロセス</strong></td> 
       <td> <p>プロジェクトに関連付ける承認プロセスを選択します。 Workfront 管理者は、プロジェクトに関連付ける前に、システムレベルの承認プロセスを定義する必要があります。 <span>承認プロセスへの管理アクセス権を持つユーザーは、グループ固有の承認プロセスを作成することもできます。</span> 承認プロセスの作成について詳しくは、<a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md" class="MCXref xref">作業アイテムの承認プロセスを作成</a>を参照してください。</p> <p>承認プロセスを追加する際は、次の点を考慮してください。 </p> 
       <ul> 
       <li>アクティブな承認プロセスのみがリストに表示されます。 </li> 
       <li> <p>システム全体およびグループ固有の承認プロセスがリストに表示されます。 プロジェクトの承認プロセス以外のグループに関連付けられている承認プロセスは、リストに表示されません。</p> <p>プロジェクトに関連付けられたグループが変更されると、グループ固有の承認プロセスが単一使用の承認プロセスになります。 プロジェクトのグループに対する変更や承認プロセスの変更が承認設定に及ぼす影響について詳しくは、<a href="../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md" class="MCXref xref">グループと承認プロセスの変更が割り当てられた承認プロセスに及ぼす影響</a>を参照してください。 </p> </li> <!--(NOTE: this bullet stays here although the sections it might appear in are QS only, so we can use the snippet for both Qs and classic)-->
       <p>プロジェクトの一括編集では、次のシナリオが存在します。</p> 
       <ul> 
       <li> <p>同じグループからプロジェクトを選択すると、システムレベルとグループレベルの両方の承認プロセスがこのフィールドに表示されます。</p> </li> 
       <li> <p>異なるグループからプロジェクトを選択すると、このフィールドにはシステムレベルの承認プロセスのみが表示されます。</p> </li> 
       <li> <p>いずれかのプロジェクトに 1 回限りの承認プロセスが添付されている場合、選択したシステムレベルまたはグループレベルの承認プロセスに置き換えられます。 </p> </li> 
      </ul> </td> 
      </tr> 
      <tr> 
      </tr> 
      </tbody> 
      </table>

1. （オプション）変更する情報に応じて、以降のセクションを引き続き編集します。

   または

   「**保存**」をクリックします。

### タスク設定 {#task-settings}

プロジェクトに追加する際に、すべての新しいタスクに関連付けるデフォルトを定義できます。

これらの設定が新規タスクの作成に与える影響については、[タスクの作成の概要](../../../manage-work/tasks/create-tasks/create-tasks-overview.md)の記事で[タスクをプロジェクトに追加する際のタスクのデフォルト](../../../manage-work/tasks/create-tasks/create-tasks-overview.md#understa)の節を参照してください。

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左パネルの「**タスク設定**」をクリックします。

   ![&#x200B; プロジェクトを編集ボックスのタスク設定](assets/nwe-task-settings-in-edit-project-box-350x211.png)

1. 「**タスク既定の承認プロセス**」フィールドで、プロジェクトに追加する際にすべての新規タスクに関連付けるタスク承認プロセスを選択します。

   タスクをプロジェクトに関連付けるには、Workfront 管理者（または承認プロセスへの管理者アクセス権を持つユーザー）が、まずタスクのシステムレベルまたはグループレベルの承認プロセスを作成する必要があります。 アクティブな承認プロセスのみがリストに表示されます。 承認プロセスの作成については、[作業アイテムの承認プロセスの作成](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)を参照してください。 プロジェクトのグループに対する変更や承認プロセスの変更が承認設定に及ぼす影響については、[グループと承認プロセスの変更が、割り当てられた承認プロセスに及ぼす影響](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/how-changes-affect-group-approvals.md)を参照してください。

   プロジェクトの一括編集では、次のシナリオが存在します。

   * 同じグループから複数のプロジェクトを選択すると、システムレベルとグループ固有の両方のタスク承認プロセスがこのフィールドに表示されます。
   * 異なるグループから複数のプロジェクトを選択すると、このフィールドにはシステムレベルのタスク承認プロセスのみが表示されます。

1. すべての新しいタスクをプロジェクトに追加する際に、それらに関連付けるカスタムフォーム（複数可）を、「**タスク既定のカスタム フォーム**」フィールドで選択します。 このフィールドでカスタムフォームを選択できるようにするには、まずカスタムフォームを作成する必要があります。 アクティブなカスタムフォームのみがリストに表示されます。 カスタムフォームの作成について詳しくは、[&#x200B; カスタムフォームの作成](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)を参照してください。 1 つのタスクに最大 10 個のカスタムフォームを関連付けることができます。
1. （オプション）予定時間数ではなく作業量を使用したタスク作業量の管理を有効にする場合は、「**作業量を使うとタスクの予定時間数を自動的に計算できます**」を選択します。

   ![&#x200B; プロジェクト編集ボックスでの作業量](assets/nwe-work-effort-on-projects-350x182.png)

1. （条件付きおよびオプション）「作業量を使うとタスクの予定時間数を自動的に計算できます」を選択した場合、各作業量レベルのドロップダウンメニューをクリックし、各レベルのパーセンテージを選択します。 次のパーセンテージ値がデフォルトです。

   | サイズ | パーセンテージ |
   |---|---|
   | 小 | 25% |
   | 中 | 50% |
   | 大 | 75% |

   >[!TIP]
   >
   >プロジェクトの更新タイプが自動に設定されていて、この設定を選択した場合、タスクの期間と作業量の割合に応じて、タスクの予定時間数が更新されます（0 に設定されている場合）。 作業量を使用してタスクの工数を計画する方法について詳しくは、[作業量の概要](../../../manage-work/tasks/task-information/work-effort.md)を参照してください。

1. （オプション）変更する情報に応じて、以降のセクションを引き続き編集します。

   または

   「**保存**」をクリックします。

### イシュー設定 {#issue-settings}

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左パネルの「**問題設定**」をクリックします。

   ![&#x200B; プロジェクトを編集ボックスのイシュー設定](assets/nwe-issue-settings-in-edit-project-box-350x306.png)

1. （オプション）「**ユーザーがインラインで問題を追加できるようにする**」オプションの選択を解除します。 デフォルトで選択されています。

   このオプションの選択を解除すると、ユーザーは、プロジェクトまたは「問題」セクションのタスクにイシューをインラインで追加できなくなります。

   >[!TIP]
   >
   >ユーザーに「新しい問題」フィールドや、新しいイシューに関連するカスタムフォームに強制的に入力させる場合は、このオプションの選択を解除します。 ユーザーがイシューをインラインで入力できるようにすると、ユーザーがイシューの作成時に「新しい問題」フィールドやカスタムフォームをスキップすることができます。 新しいイシューのフィールドやカスタムフォームの設定については、[リクエストキューの作成](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)を参照してください。

   このオプションの選択を解除する場合、プロジェクトまたはタスクにイシューを追加する権限を持つユーザーは、次の方法でイシューを追加できます。

   * プロジェクトまたはタスクの「問題」セクションのイシューリストの上部にある「新しい問題」をクリックします。
   * プロジェクトをリクエストキューとして設定すると、新しいリクエストをリクエストエリアに入力できます。

   >[!NOTE]
   >
   >一括でプロジェクトを編集する場合、この設定は、少なくとも 1 つのプロジェクトで有効になっている場合に有効になり、選択したすべてのプロジェクトで無効になっている場合に無効になります。

   <!--drafted for bulk edit projects: the statement above needs to be corrected when the new UI for bulk edit projects is updated; not sure if we'll need to describe this at all or we can cover this in  a "Considerations" mini section inside the Editing in bulk section below- ??? -->

1. （オプション）変更する情報に応じて、以降のセクションを引き続き編集します。

   または

   「**保存**」をクリックします。

### アクセス {#access}

ユーザーがプロジェクトに対して受け取る権限、およびこれらのオブジェクトタイプのいずれかと対話する際にプロジェクト内のタスクと問題を定義できます。

>[!IMPORTANT]
>
>プロジェクトの編集時にプロジェクト、タスク、および問題に対する権限を変更すると、ユーザーがアクセス権を変更した後にこれらのオブジェクトタイプを操作する際に、権限がどのように付与されるかを確認できます。
>
>この設定を変更しても、ユーザーが既に割り当てられている、または含まれている項目に対するユーザーの権限は、オブジェクトの種類にさかのぼって変更されません。


1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルで「**アクセス**」をクリックします。

   ![&#x200B; プロジェクトを編集ボックス内のアクセス領域](assets/nwe-access-in-edit-project-box-350x262.png)

1. プロジェクトに関する以下の&#x200B;**アクセス**&#x200B;情報を指定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>誰かがタスクに割り当てられたとき</strong></td> 
      <td><p>タスクへのアクセス権を<strong>表示</strong>、<strong>参加</strong>、または<strong>管理</strong>から選択します。 タスクに割り当てられたユーザーには、タスクへのこのアクセス権が自動的に付与されます。</p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>プロジェクトへのアクセス権も付与</strong></td> 
      <td><p>プロジェクトへのアクセス権を<strong>表示</strong>、<strong>参加</strong>、または<strong>管理</strong>から選択します。 タスクに割り当てられたユーザーにも、プロジェクトへのこのアクセス権が自動的に付与されます。<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>誰かがイシューに割り当てられたとき</strong></td> 
      <td><p>イシューへのアクセス権を<strong>表示</strong>、<strong>参加</strong>、または<strong>管理</strong>から選択します。 イシューに割り当てられたユーザーには、そのイシューに対するこのアクセス権が自動的に付与されます。 詳しくは、<a href="../../../workfront-basics/grant-and-request-access-to-objects/share-an-issue.md" class="MCXref xref">イシューの共有</a>を参照してください。<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>プロジェクトへのアクセス権も付与</strong></td> 
      <td><p>プロジェクトへのアクセス権を<strong>表示</strong>、<strong>参加</strong>、または<strong>管理</strong>から選択します。 イシューに割り当てられたユーザーにも、プロジェクトへのこのアクセス権が自動的に付与されます。<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>誰かがリクエストを送信したとき：アクセス権を付与</strong></td> 
      <td><p>リクエストへのアクセス権を<strong>表示</strong>、<strong>参加</strong>、または<strong>管理</strong>から選択します。 プロジェクトがリクエストキューでもあり、ユーザーがリクエストをプロジェクトに送信すると、ユーザーは、送信したリクエストに対してこのアクセス権を付与されます。 プロジェクトをリクエストキューとして設定する方法については、<a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">リクエストキューの作成</a>を参照してください。<br></p></td> 
     </tr> 
     <tr data-mc-conditions=""> 
      <td role="rowheader"><strong>同じ会社のユーザーは、すべてのリクエストに対して同じ権限を継承します。</strong></td> 
      <td><p>同じ会社のユーザーが、リクエストを送信したかどうかに関わらず、プロジェクトのすべてのリクエストに同じアクセス権を持つようにする場合は、このフィールドを選択します。<br></p></td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>誰かがこのプロジェクトへのアクセス権を付与された場合、次に対するデフォルトのアクセス権を示します。</strong></td> 
      <td><p>プロジェクトがユーザーと共有されている場合、ユーザーにそのプロジェクトで持たせたいアクセスオプションを選択します。 ユーザーが<strong>閲覧者</strong>、<strong>参加者</strong>、または<strong>管理者</strong>に指定されている場合は、プロジェクトを共有する際に、そのユーザーのアクセスに使用する特定のオプションを選択します。 </p><p><strong>Manage</strong>権限レベルの<strong>Delete</strong> アクセスは、ユーザーがプロジェクト自体を削除できるかどうかを決定します。 プロジェクトへの<strong>管理</strong> アクセス権を持つユーザーは、このオプションが選択されているかどうかに関係なく、プロジェクト内のタスクとイシューを削除できます（タスクとイシューに対する<strong>管理</strong>権限がある場合）。 </p></td> 
     </tr> 
    </tbody> 
   </table>

1. 「**保存**」をクリックします。


### コメント

1. 前述の説明に従って、プロジェクトの編集を開始します。
1. 左側のパネルで「**コメント**」をクリックします。

   ![project-comment-in-edit-project-box](assets/project-comment-in-edit-project-box.png)

1. 指定したスペースにコメントを追加します。 Workfrontは、プロジェクトの「更新」エリアにコメントを追加します。 作業の更新について詳しくは、[作業の更新](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md)を参照してください。
1. 「**保存**」をクリックします。


## プロジェクトヘッダーでのプロジェクトの編集（制限あり）

プロジェクトヘッダーで限られた情報を編集することができます。

システム管理者またはグループ管理者は、プロジェクトヘッダーに表示されるフィールドをカスタマイズできます。

![&#x200B; プロジェクトヘッダー](assets/project-header-350x18.png)

デフォルトでは、次のフィールドがプロジェクトヘッダーに含まれています。

* プロジェクト名
* 完了率
* プロジェクト所有者
* 予定完了日時

  >[!NOTE]
  >
  >このフィールドは、プロジェクトが「完了日」からスケジュールされている場合にのみ編集できます。 プロジェクトが開始日からスケジュールされる場合、Workfront は、タスクの期間に基づいて予定完了日時を計算します。

* 状況

  >[!NOTE]
  >
  >このフィールドは、プロジェクトの「状況タイプ」が「手動」の場合にのみ編集できます。 「状況タイプ」が「進捗ステータス」に設定されている場合、Workfront はタスクの進行状況に基づいて状況を計算します。 詳しくは、[プロジェクト状況と状況タイプの概要](../../../manage-work/projects/manage-projects/project-condition-and-condition-type.md)を参照してください。

* ステータス
* 現在の承認プロセスで承認者として設定されている場合、承認の決定を行う

## プロジェクトを一括編集

プロジェクトを一括編集すると、選択したすべてのプロジェクトの情報を同時に更新できます。

プロジェクトを一括編集する際は、次の点を考慮してください。

* 選択したすべてのプロジェクトに対して変更する情報は、「リソースマネージャー」を除き、個々のプロジェクトに関する既存の情報を上書きします。

  プロジェクトを一括編集する際に新しいリソースマネージャーを追加すると、選択したすべてのプロジェクトにそのマネージャーが追加されます。 選択したプロジェクトに他のリソースマネージャーが関連付けられている場合、一括編集で追加されたプロジェクトに加えて、それらのリソースマネージャーもプロジェクトに残ります。

* 同じフィールドに異なる値を持つプロジェクトを選択すると、フィールドの「プロジェクトを編集」ボックスに「複数の値」のインジケーターが表示されます。 チェックボックス、ラジオボタン、切替スイッチの各フィールドの横には、「複数の値」インジケーターが表示されます。

  ![一括編集プロジェクトボックス内の日付に対する複数の値インジケーター](assets/multiple-values-indicator-dates-bulk-edit-projects.png)

* 「複数の値」インジケーターに加えて、選択したプロジェクトの 1 つ以上で選択したオプションが異なる場合、複数のオプションがあるフィールドは、次のいずれかの方法で表示されます。

  * チェックボックスフィールドには、選択したプロジェクトの一部ではチェックされているが、すべてではチェックされていないオプションにチェックボックスの代わりに、線が表示されます。

    ![一括編集プロジェクトボックスの「複数の値インジケーター」チェックボックス &#x200B;](assets/multiple-values-indicator-check-boxes-bulk-edit-projects.png)

  * 切替スイッチタイプのフィールドはグレー表示になり、選択した一部のプロジェクトで有効になっているが、すべてのプロジェクトで有効になっていないオプションが中央に表示されます。

  ![一括編集プロジェクトで複数の値が強調表示される](assets/multiple-values-highlighted-bulk-edit-projects.png)

  * 一部のオプションが選択されているが、すべてではないラジオボタンタイプのフィールドは、すべてのラジオボタンが空として表示されます。

    ![複数の値インジケーターラジオボタン一括編集プロジェクトボックス &#x200B;](assets/multiple-values-indicator-radio-buttons-bulk-edit-projects.png)

* 複数オプションフィールドで 1 つのオプションを更新する場合（切替スイッチまたはチェックボックスのセットとして表示されるフィールドなど）、他のすべてのオプションは選択したプロジェクト間で一致する必要があります。

  >[!IMPORTANT]
  >
  >例えば、3 つのチェックボックス（オプション 1、オプション 2、およびオプション 3）を持つチェックボックスフィールドがあり、すべてのプロジェクトで「オプション 1」がオフになっている場合、「オプション 2」と「3」が一部のプロジェクトではオンになり、選択した他のプロジェクトではオフになっています。 すべてのプロジェクトで「オプション 1」をオンにする場合は、選択したすべてのプロジェクトで「オプション 2」と「3」を一致させてから変更を保存する必要があります。そのため、選択したすべてのプロジェクトで一致させるには、選択または選択を解除します。 オプションを変更しない場合は、フィールドをそのまま保存でき、プロジェクトはすべてのオプションに対して現在の選択を維持します。

* 異なるグループに属する複数のプロジェクトを選択する場合、ステータスフィールドに表示されるステータスは、グループレベルのステータスではなく、システムレベルのステータスになります。

* 異なる種類のドキュメントストレージを持つ複数のプロジェクトを選択し、選択したプロジェクトのPortfolioまたはプログラムを更新する場合、従来のWorkfront ストレージプロジェクトをAdobe クラウドストレージポートフォリオに関連付けることはできません。 その逆も同じです。 この場合、一度に同じストレージタイプを持つプロジェクトのみを選択してください。

  Workfront インスタンスには、両方の種類のドキュメントストレージがない可能性があります。

プロジェクトの一括編集

{{step1-to-projects}}

1. リスト内の複数のプロジェクトを選択します。
1. リストの上部にある&#x200B;**編集** アイコン ![編集アイコン &#x200B;](assets/edit-icon.png)をクリックします。
**プロジェクトを編集**&#x200B;ダイアログボックスが開きます。

   ![一括モーダルでプロジェクトを編集](assets/edit-projects-in-bulk-modal-unshimmed.png)

Workfront 管理者またはグループ管理者がレイアウトテンプレートを変更する方法によっては、「プロジェクトを編集」ボックスの左側のパネルにあるエリアまたはこれらのエリアに表示されるフィールドが再配置されるか、表示されない場合があります。 詳しくは、[レイアウトテンプレートを使用して詳細ビューをカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)を参照してください。

1. 選択したプロジェクトに関する一般情報を編集するには、「**概要**」をクリックします。  概要エリアの編集について詳しくは、この記事の[概要](#overview)の節を参照してください。

   >[!TIP]
   >
   >編集したフィールドは、薄い紫の背景で表示されます。

1. 選択したプロジェクトに関連付けられたカスタムフォームを編集、追加、または置き換える場合、「**カスタムフォーム**」をクリックします。

   選択したすべてのプロジェクトに添付されるカスタムフォームは、**カスタムフォーム**&#x200B;領域の共通の&#x200B;**サブセクションの**&#x200B;カスタムフォームで表示されます。

   ![&#x200B; プロジェクトの一括編集で共通のカスタムフォーム &#x200B;](assets/custom-forms-in-common-unshimmed.png)

   >[!TIP]
   >
   >   選択したすべてのプロジェクトに共通するフォームの名前は、「プロジェクトを編集」ボックスの左パネルに表示されます。

1. **カスタムフォームを追加**&#x200B;フィールドにカスタムフォームの名前を入力します。


   ![Formsは既にプロジェクトの一括編集でインジケーターを添付しています](assets/forms-already-attached-indication-in-bulk-editing-projects-unshimmed.png)

   選択したプロジェクトに既に添付されているカスタムフォームは、**カスタムフォームを追加**&#x200B;フィールドの&#x200B;**添付されたフォーム**&#x200B;サブセクションに表示されます。

   プロジェクトに関連付けることはできるが、選択したプロジェクトに添付されていない追加のカスタムフォームは、「**カスタムフォームを追加**」フィールドの「**フォームを追加**」サブセクションに表示されます。

1. 「**カスタムフォームを追加**」または「**フォームを追加**」サブセクション内でリストに表示されたら、追加のカスタムフォームをクリックして選択します。

   選択したプロジェクトの一部にカスタムフォームが既に添付されている場合、フォームを追加する際に、フォームの名前の横に、既にフォームが添付されているプロジェクトの数が表示されます。

1. （オプション）カスタムフォーム名の右にある&#x200B;**x**&#x200B;アイコンをクリックし、「**削除**」をクリックして、選択したすべてのプロジェクトから削除します。

   >[!CAUTION]
   >
   >カスタムフォームを削除すると、フォーム上の既存のカスタムフィールド情報がすべて失われます。 これは復元できません。

   カスタムフォームの編集について詳しくは、この記事の、[カスタムフォーム](#custom-forms)の節を参照してください。

1. 選択したすべてのプロジェクトの財務情報を編集するには、「**財務**」をクリックします。
財務エリアの編集について詳しくは、この記事の、[財務](#finance)の節を参照してください。
1. 選択したすべてのプロジェクトの設定を編集するには、「**プロジェクト設定**」をクリックします。
プロジェクト設定エリアの編集について詳しくは、この記事の、[プロジェクト設定](#project-settings)の節を参照してください。
1. 選択したすべてのプロジェクトのタスク設定を編集するには、「**タスク設定**」をクリックします。
タスク設定エリアの編集の編集について詳しくは、この記事の、[タスク設定](#task-settings)の節を参照してください。
1. 「**イシューの設定**」をクリックして、選択したすべてのプロジェクトのイシューの設定を編集します。
イシューの設定エリアの編集について詳しくは、この記事の、[イシューの設定](#issue-settings)の節を参照してください。
1. 選択したすべてのプロジェクトのアクセス設定を編集するには、「**アクセス**」をクリックします。
アクセスエリアの編集について詳しくは、この記事の、[アクセス](#access)の節を参照してください。
1. 「**コメント**」をクリックし、指定されたスペースにコメントを追加します。 Workfrontは、各プロジェクトの&#x200B;**更新**&#x200B;領域にコメントを追加します。 作業の更新について詳しくは、[作業の更新](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md)を参照してください。
1. （オプション）「プロジェクトを編集」ボックスに追加した情報を削除するには、編集したフィールドの上にポインタを合わせて、フィールドの右上にある「**x**」破棄アイコンをクリックします。

   ![&#x200B; フィールド編集プロジェクトの一括破棄アイコン &#x200B;](assets/discard-icon-for-field-edit-projects-in-bulk-unshimmed.png)

1. （オプション）**プロジェクトを編集**&#x200B;ページの最下部で「**キャンセル**」をクリックして、すべてのプロジェクトに対して行われたすべての変更を削除します。
1. 「**保存**」をクリックします。


<!--
 Old information for how to bulk edit in classic/ before project bulk edit redesign: 

### Edit projects in bulk in the Production environment

To edit projects in bulk:

1. Click the **Main Menu** icon ![Main Menu icon](assets/main-menu-icon.png) in the upper-right corner of Adobe Workfront.

1. Click **Projects**.  
1. Select several projects in the list.
1. Click **Edit**.

   The **Edit Projects** dialog box opens.

   ![Edit projects in bulk](assets/edit-projects-in-bulk-nwe-350x303.png)

1. Specify the information on all selected projects in the following sections:

   * **Overview**

     For information, see the [Overview](#overview) section in this article.
   
   * **Finance**

     For information, see the [Finance](#finance) section in this article.
   
   * **Portfolio**

     For information, see the "Project association" section in the [Overview](#overview) section in this article.
   
   * **Settings**

     For information, see the [Project Settings](#project-settings) section in this article.
   
   * **Access**

     For information, see the [Access](#access) section in this article.
   
   * **Custom Forms**

     For information, continue with step 7 below.

     <!--   
     <p>(NOTE: make sure this stays accurate)</p>   
     

   * **Tasks**

     For information, see the [Task Settings](#task-settings) section in this article.
   
   * **Issues**

     For information, see the   [Issue Settings](#issue-settings) section in this article.
   
   * **Comment**

     For information, continue with step 9 below.

     <!--   
     <p>(NOTE: ensure this step stays accurate)</p>   
     


1. (Optional) In the Settings area, select any of the following options:

   * **Recalculate Costs and Revenues**: Select this option to recalculate Costs and Revenues on all projects selected.
   * **Recalculate Timelines**: Select this option to recalculate the Timelines of all projects selected.
   * **Recalculate Scorecards**: Select this option to recalculate the Scorecard values for all projects selected.

   ![recalculate_costs__scorecards__etc_in_bulk_edit_for_projects.PNG](assets/recalculate-costs--scorecards--etc-in-bulk-edit-for-projects-350x225.png)

1. Click **Custom Forms** to edit the custom forms attached to all the projects selected.

   If the projects selected do not have any common custom forms, no forms are listed in this section.

   You can edit only the fields on the forms that are attached to all projects selected and which you have permissions to edit. 

1. (Optional) In the Custom Forms section, select the **Recalculate Custom Expressions** option to ensure that all Calculated Custom Fields that are on the Custom Forms attached to the projects selected are up to date.

   >[!IMPORTANT]
   >
   >We recommend not to select more than 500 projects at a time when you recalculate custom expressions.

1. (Optional) Click **Comment**, then select the Post an update to each project box and specify a comment that you want to display in the updates stream of the project in the available field and do one of the following:

   * Click the **People** icon ![People icon](assets/people-icon-updates-classic.png) to tag a user who will be notified about your comment.
   * Click the **Lock** icon ![Lock icon](assets/lock-icon-open-updates-classic.png) to restrict your comment only to people within your company.

   This comment is visible for everyone with View access to the project and with access to view Notes.

1. Click **Save Changes**.

   All changes you made are now visible on all the selected projects.

-->
