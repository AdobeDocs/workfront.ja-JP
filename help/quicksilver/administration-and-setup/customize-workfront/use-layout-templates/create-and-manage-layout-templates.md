---
title: レイアウトテンプレートの作成と管理
user-type: administrator
content-type: overview
product-area: system-administration;templates
navigation-topic: layout-templates
description: Workfront の管理者またはグループ管理者は、レイアウトテンプレートを作成および変更して、Workfront のレイアウト要素をユーザーに合わせてカスタマイズできます。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 53076920-3b13-4b65-85cb-38096cf2d04d
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/GCYA2gCPqH7WMG7n3Whi0VOzyzeZ-zz9mcezSVVfPbs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '577'
ht-degree: 69%
---
# レイアウトテンプレートの作成と管理

{{preview-fast-release-general}}

<!--Audited: 12/2023-->

<!--
**DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.
-->

Adobe Workfront の管理者またはグループ管理者は、レイアウトテンプレートを作成および変更して、Workfront で次のレイアウト要素をユーザーに合わせてカスタマイズできます。

* メインメニュー
* 左側のナビゲーションパネル
* ホームエリア
* 概要パネル
* 担当者がリストやレポートで使用するビュー、フィルターおよびグループ化を示します。
* 画面上の用語
* オブジェクトヘッダー
* オブジェクトのその他のメニュー（3点メニュー）

レイアウトテンプレートを作成または変更した後、個人ユーザー、チーム、グループまたは担当業務に割り当てることができます。

すべてのユーザーのデフォルトの Workfront レイアウトは、アクセスレベルとライセンスタイプに応じて異なります。 例えば、一部のユーザーは、メインメニューに一部の領域が表示されない場合があります。 詳しくは、[デフォルトの Adobe Workfront レイアウトについて](../../../administration-and-setup/customize-workfront/use-layout-templates/about-the-default-wf-layout.md)を参照してください。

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

## レイアウトテンプレートの作成と管理に関する考慮事項

* ユーザーは、独自のレイアウトの一部の領域をカスタマイズできます。 レイアウトテンプレートを変更すると、変更内容は、上書きやリセットを行わなくても、カスタマイズした内容と結合されます。 このことは、ユーザーを新しいレイアウトテンプレートに割り当てる場合にも当てはまります。
* 他のユーザーを編集できる標準またはプランのライセンスを持つグループ管理者とユーザーは、プロファイルの編集時に管理できるユーザーに、システムレベルおよびグループレベルのレイアウトテンプレートを追加できます。
* グループ管理者は、レイアウトテンプレートを担当業務やチームに割り当てることはできません。

レイアウトテンプレートについて詳しくは、[レイアウトテンプレート](../../../administration-and-setup/customize-workfront/use-layout-templates/use-layout-templates-customize-ui.md)を参照してください。

## レイアウトテンプレートを作成または変更

{{step-1-to-setup}}

1. 左側のパネルで、**インターフェイス**／**レイアウトテンプレート**&#x200B;をクリックします。

1. **新しいレイアウトテンプレート**&#x200B;をクリックします。

   レイアウトテンプレートを編集するには：

   * 変更するレイアウトテンプレートの名前をクリックするか、
   * <span class="preview">Select リストのレイアウトテンプレートの横にあるチェックボックスをオンにし、画面下部のアクションバーで&#x200B;**編集**&#x200B;をクリックします。</span>

     アクションバーと強化リストのその他の機能について詳しくは、[強化リストの使用](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md)を参照してください。

1. レイアウトテンプレートを作成する場合は、**レイアウトテンプレート名**&#x200B;と（オプション）それに&#x200B;**説明**&#x200B;を入力します。

1. 次の記事の説明に従って、ユーザーインターフェイスの領域をカスタマイズします。

   * [レイアウトテンプレートを使用したメインメニューのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-main-menu.md)
   * [レイアウトテンプレートを使用した左パネルのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)
   * [レイアウトテンプレートを使用して詳細メニューをカスタマイズする](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-more-menu.md)
   * [レイアウトテンプレートを使用した固定ページのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)
   * [レイアウトテンプレートを使用して詳細ビューをカスタマイズする](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-details-view-layout-template.md)
   * [レイアウトテンプレートを使用した概要パネルのカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-home-summary-layout-template.md)
   * [レイアウトテンプレートを使用したホームのカスタマイズ](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-new-home-layout-template.md)
   * [レイアウトテンプレートを使用してランディングページをカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-landing-page.md)
   * [レイアウトテンプレートを使用したフィルター、表示およびグループ化のカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-fvg-list-controls-layout-template.md)
   * [レイアウトテンプレートを使用したユーザーインターフェイスの用語のカスタマイズ](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-terminology.md)
1. （オプション）書き出しをクリックして、レイアウトテンプレートのリストを次の形式のファイルに書き出します。

   * CSV
   * XLSX

1. 次の記事で説明するように、引き続きレイアウトテンプレートをテストし、ユーザーが使用できるようにします。

   * [新しいレイアウトテンプレートをテスト &#x200B;](../../../administration-and-setup/customize-workfront/use-layout-templates/test-a-layout-template.md)
   * [レイアウトテンプレートの管理アクセス権を付与](../../../administration-and-setup/customize-workfront/use-layout-templates/grant-admin-access-layout-template.md)
   * [レイアウトテンプレートにユーザーを割り当て](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)

>[!TIP]
>
>レイアウトテンプレートをコピーして、コピーしたバージョンを変更することで、レイアウトテンプレートを作成することもできます。 詳しくは、[レイアウトテンプレートをコピー](../../../administration-and-setup/customize-workfront/use-layout-templates/copy-a-layout-template.md)を参照してください。

