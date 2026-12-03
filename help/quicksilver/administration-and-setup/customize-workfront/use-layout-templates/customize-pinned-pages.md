---
title: レイアウトテンプレートを使用したピン留めページのカスタマイズ
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: レイアウトテンプレートでは、Adobe Workfront の上部に、ユーザーに常に利用できるようにしておきたいページをピン留めすることができます。 これらは、メインメニューまたはダッシュボードからアクセスできるページです。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 60%
---
# レイアウトテンプレートを使用した固定されたページのカスタマイズ

{{preview-fast-release-general}}

レイアウトテンプレートでは、Adobe Workfront の上部に、ユーザーに常に利用できるようにしておきたいページをピン留めすることができます。 これらは、メインメニュー![&#x200B; メインメニューアイコン &#x200B;](assets/main-menu-icon-left-nav.png)を介してアクセスできるページまたはダッシュボードのいずれかです。

ユーザーが独自に追加したピン留めは、レイアウトテンプレートに追加したピン留めの右側に表示されます。

ページのピン留めの詳細については、[ページを固定してワークスペースをカスタマイズ](../../../workfront-basics/the-new-workfront-experience/pin-pages.md)を参照してください。

レイアウトテンプレートについて詳しくは、[レイアウトテンプレートの作成と管理](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)を参照してください。

グループのレイアウトテンプレートについて詳しくは、[グループのレイアウトテンプレートの作成と変更](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md)を参照してください。

レイアウトテンプレートを設定した後、変更を他のユーザーに表示するために、ユーザーに割り当てる必要があります。 レイアウトテンプレートのユーザーへの割り当てについて詳しくは、[ユーザーのレイアウトテンプレートへの割り当て](../use-layout-templates/assign-users-to-layout-template.md)を参照してください。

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
  </tr> 
  <tr> 
   <td>アクセスレベル設定</td> 
   <td> <p>これらの手順をシステムレベルで実行するには、システム管理者のアクセスレベルが必要です。</p>
        <p>グループに対して実行するには、そのグループの管理者である必要があります。</p> </td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## レイアウトテンプレートを使用してページをピン留め

1. [レイアウトテンプレートを作成および管理](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)で説明されるように、レイアウトテンプレート上での作業を開始します。
1. **上部ナビゲーションエリア**&#x200B;の下で、「**新しいピン留めを追加**」をクリックします。

1. 表示されるドロップダウンメニューで、以下のいずれかを行います。

   * 以下の領域からSelect:

     * カレンダー
     * ダッシュボード
     * ドキュメント
     * Goals
     * ホーム
     * マイ更新
     * ポートフォリオ
     * プログラム
     * プロジェクト
     * レポート
     * リクエスト
     * リソース
     * シナリオ
     * チーム
     * テンプレート
     * タイムシート
     * ユーザー
     * ブループリント
     * プランニング
     * <span class="preview"> カスタムアプリケーション </span>

     >[!NOTE]
     >
     > <span class="preview"> カスタムアプリケーションをメインメニューオプションとして使用するには、個別に作成する必要があります。 詳しくは、[Adobe App Builderを使用したWorkfront用カスタムアプリケーションの作成](/help/quicksilver/app-builder/app-builder.md)を参照してください。</span>

     >[!IMPORTANT]
     >
     >目標、シナリオ、およびプランニング領域を表示するには、追加のライセンスが必要です。
     >
     >* Workfront Goals について詳しくは、[Adobe Workfront Goals の概要](../../../workfront-goals/goal-management/wf-goals-overview.md)を参照してください。
     >
     >* Workfront のシナリオプランナーについて詳しくは、[シナリオプランナーの概要](../../../scenario-planner/scenario-planner-overview.md)を参照してください。
     >
     >* Workfront計画について詳しくは、[Adobe Workfront計画の基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)を参照してください。

   * 「**ダッシュボードを追加**」をクリックします。
     * **クイックリンク名** フィールドにわかりやすい名前を入力します。
     * 「Select」を選択し、ダッシュボードを選択します。
     * 「**追加**」をクリックします。

1. 前の手順を繰り返して、他のページをピン留めします。

1. （オプション）ピン留めされたページの名前を変更し、並べ替え、削除するには：

   1. その他メニューアイコン ![詳細アイコン &#x200B;](assets/more-icon.png)をクリックし、**ピンの管理**&#x200B;を選択します。
   1. **ピンの管理** ボックスで、次の1つ以上の操作を行います。

      * ピン留めされたページの名前を変更するには、**編集** アイコンをクリックします。 新しい名前を入力し、チェックマークアイコンをクリックして確認します。
      * ピン留めしたページを表示する順序でドラッグ&amp;ドロップします。
      * **削除** アイコンをクリックして、ピン留めされたページをリストから削除します。

1. レイアウトテンプレートのカスタマイズを続行します。 「**適用**」はいつでもクリックして、進行状況を保存できます。

   または

   カスタマイズが完了したら、**保存して閉じる**&#x200B;をクリックします。
