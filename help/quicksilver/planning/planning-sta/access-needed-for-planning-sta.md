---
title: スタンドアロン製品としてのAdobe Workfront Planningに必要なアクセス
description: ここでは、スタンドアロン製品としてのAdobe Workfront Planningのライセンス、アクセスレベル、およびユーザー機能について説明します。
last-update: 2026-04-01T18:02:40.000Z
git-commit-file: 8cc175490a6aa1db68b238edbdf9da9da7fbb258
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '1049'
ht-degree: 3%
---
<!--

Update metadata with this at release:
---
title: Access Required for Planning Standalone
description: This article describes how you can benefit from using the standalone version of Adobe Workfront Planning.
feature: Workfront Planning (******************ask Bob for a new feature???***********)
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
---
-->

# スタンドアロン製品としてのAdobe Workfront Planningに必要なアクセス

>[!IMPORTANT]
>
>ここでは、スタンドアロン製品として購入した場合のAdobe Workfront計画について説明します。 Workfront Workflow パッケージを購入しておらず、Adobe Workfront Planningのみのパッケージを購入した場合は、この記事を参照してください。
>
>Workfront Workflow パッケージと一緒に購入した場合のAdobe Workfront Planningについて詳しくは、[Adobe Workfront Planningの基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)を参照してください。

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


ここでは、スタンドアロン製品としてのAdobe Workfront Planningのライセンス、アクセスレベル、およびユーザー機能について説明します。

## Workfront計画パッケージ

お客様は、次のスタンドアロンのWorkfront計画パッケージのいずれかを購入できます。

* Prime
* 選択
* Ultimate

次の表に、各パッケージに含まれる内容を示します。

| プランニング機能 | 選択 | Prime | Ultimate |
| --- | --- | --- | --- |
| プランニング、オーケストレーション、キャンペーン管理 | ✓ | ✓ | ✓ |
| 無制限のワークスペース | ✓ | ✓ | ✓ |
| ワークスペースあたりのレコード数 | 25,000 | 500,000 | 1,000,000 |
| 合計レコード数（すべてのワークスペース） | 500,000 | 2,000,000 | 制限なし |
| グローバルレコードタイプとワークスペース間の接続 | — | ✓ | ✓ |
| リリース時の今後の機能へのアクセス | 一部 | 一部 | Most |

## Workfront計画パッケージの可用性

<!--
the bullets repeat in the "Planning overview" article
-->

Workfront Planningは、次のいずれかのWorkfront パッケージを購入するとアクセスできます。

* Workfront WorkflowとWorkfront Planningを統合。 組織内のすべてのユーザーには、ワークフローとプランニングライセンスがあります。 これにより、すべてのユーザーは、両方のモジュールのすべてのWorkfront機能に完全にアクセスできます。

* Workfront Workflow for everyone in your organization and Workfront Planning only for some users in your organization. これにより、ユーザーはワークフローのすべての機能に完全にアクセスできるようになり、プランニングライセンスを割り当てられたユーザーはプランニング機能に限定されます。

* Workfront Planningは、組織内のユーザー向けのスタンドアロン製品です。 これにより、Workfront ワークフロー機能やプランニング機能にアクセスできなくなります。

スタンドアロン製品としてPlanningに含まれる機能について詳しくは、「[&#x200B; スタンドアロン製品としてWorkfront Planningを使い始める](/help/quicksilver/planning/planning-sta/planning-sta-overview.md)」の「スタンドアロン製品としてAdobe Workfront Planningに含まれる機能」の節を参照してください。

## ユーザーライセンスとアクセスレベル

<!-- should this be moved to the Manage users in Planning article??-->

プランニングライセンスは、ユーザーに割り当てられたアクセスレベルの一部です。

スタンドアロン製品としてPlanningを使用する場合、ライセンスをアクセスレベルに割り当てることはできません。ユーザーに割り当てられたアクセスレベルに含めるように既にハードコードされています。

お客様が購入するWorkfront計画パッケージの組み合わせに応じて、お客様のユーザーに対して次のいずれかのアクセスレベルが設定されている場合があります。

* **Planning Administrator**: Workfront Planning パッケージで使用できます。 ユーザーがAdmin Consoleに追加されると、計画管理者は自動的に割り当てられます。
* **Planning Standard**：すべてのWorkfront Planning パッケージで使用できます。 このアクセスレベルは、作成時にユーザーに割り当てることができます。

<!--
this is not available for Planning STA: 
* **Planning Contributor**: Available for the following customers: 

    * Customers that purchase equal amounts of Workflow and Planning packages together. In this case, Planning Contributors have limited access to Planning objects.
    * Customer that purchase unequal amounts of Workflow and Planning packages. In this case, Planning Contributors have read-only access to Planning objects.

-->

各スタンドアロンのPlanning ライセンスは、システム内の役割にマッピングされ、製品のどの領域にアクセスできるかを制御します。

次の表に、スタンドアロン製品として購入した場合のWorkfront Planningの各ライセンスの種類とその機能を示します。

| 機能/ライセンスタイプ | 計画管理者 | 計画標準 |
| --- | --- | --- |
| アクセスレベルの説明 | 完全なシステムアクセス | ワークスペースとコンテンツを管理し |
| メインメニューのプランニングエリア | ✔ | ✔ |
| メインメニューのユーザーエリア | ✔ | 表示のみ |
| メインメニューのリクエスト領域 | ✔ | ✔ |
| メインメニューの設定領域 | ✔ | |
| ワークスペースとそのコンテンツの管理 | ✔ | ✔ |
| プランニングデータをチームと共有する | ✔ | ✔ |
| リクエストの送信 | ✔ | ✔ |
| ユーザーの作成または編集 | ✔ | |
| ユーザーリストの表示 | ✔ | 表示のみ |
| 設定/チーム | ✔ | |
| 設定/別名でログイン | ✔ | |
| 設定/カスタム四半期 | ✔ | |
| 設定/システム/顧客情報 | ✔ | |
| 設定/システム/環境設定 | ✔ | |

ユーザーのアクセスレベルの割り当てについて詳しくは、[Adobe Workfront Planningのユーザーの管理をスタンドアロン製品](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)を参照してください。

## ナビゲーションエリアとアクセスレベルの依存関係

Planning ライセンスによっては、グローバルナビゲーションで使用できる領域が異なる場合があります。

<!--
>[!NOTE]
>
>Workfront-specific toolbar actions (Search, Recents, Favorites, Notifications) are not available in the Workfront header for any Standalone user.
-->

### 計画管理者ナビゲーションの概要

<!--
Managing your Adobe Workfront Planning instance is similar to managing an Adobe Workfront with Planning instance, but there are some differences.
-->

Planning管理者のアクセス・レベルを持つユーザーには、次の機能があります。

* システムへの完全な管理アクセス権があります。
* ユーザーの作成と編集、チームの管理、カスタム四半期の設定、すべての設定サブページへのアクセスが可能です。

  詳しくは、次を参照してください。

  * [Adobe Workfront Planningのユーザーをスタンドアロン製品として管理する](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)
  * [スタンドアロン製品としてのAdobe Workfront Planningでのチーム管理](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)
* リクエストを送信および管理できます。

  詳しくは、[Adobe Workfront計画リクエスト：記事インデックス &#x200B;](/help/quicksilver/planning/requests/requests-article-index.md)を参照してください。
* メインメニューには次の領域があります。

  * **Planning**: Planning オブジェクトを作成、削除、共有、接続するための完全な機能を備えています。
  * **ユーザー**: ユーザーを追加し、そのプロファイルを編集できます。
  * **リクエスト**
  * **設定**
* 設定領域に次のセクションがあります。

  * **チーム**: チームを追加、削除、または編集できます。 編集は、チーム名、説明、メンバーに限定されます。フィルター、表示、グループ化、書き出しのコントロールは使用できません。
  * **別名でログイン**: トラブルシューティングのために別のユーザーを偽装します。
  * **カスタム四半期**：計画タイムラインビューに表示されるカスタム会計四半期を設定します。
  * システム

* システム領域に次のセクションがあります。

  * **お客様の情報**：お客様と組織の詳細を表示します。
  * **環境設定**: システムレベルの環境設定を確認して設定します。

### Planning Standard ナビゲーションの概要

Planning Standardのアクセス・レベルを持つユーザーには、次の機能があります。

* ワークスペースとそのコンテンツを管理できます。
* リクエストを送信および管理できます。

  詳しくは、[Adobe Workfront計画リクエスト：記事インデックス &#x200B;](/help/quicksilver/planning/requests/requests-article-index.md)を参照してください。
* Planning Standardのユーザーは、メインメニューの次の領域にアクセスできます。

  * **計画中**
  * **ユーザー**：ユーザーには表示専用のアクセス権があります。 ユーザーを作成または編集することはできません。<!--not sure if this is still true-->
  * **リクエスト**

* セットアップまたはそのセクションにアクセスできません。

## スタンドアロン製品としてのPlanningのアクセス・レベルの設定

<!--In the Production environment,--> アクセス・レベルは、スタンドアロン製品としてPlanningを購入する際に組み込まれたもので、Planning ユーザー用に設定することはできません。

<!--
<span class="preview">In the Preview environment, you can configure custom access levels for users which you can assign.</span>
-->

Planning管理者としてユーザーにアクセス・レベルを割り当てるには、次の手順に従います。

* Adobe Consoleでユーザーを作成します。

  次のシナリオが存在します。

  * 管理者としてAdobe Consoleに追加されたユーザーは、Workfront PlanningでPlanning Administratorのアクセスレベルを受け取ります。
  * Adobe Consoleに追加されたユーザーは、Workfront Planningのアクセスレベルに割り当てられたPlanning Standard ライセンスを持つことができます。 これは、Workfront Planningの新規ユーザーにスタンドアロン製品として割り当てることができる唯一のライセンスです。

詳しくは、「[Adobe Workfront Planningのユーザーをスタンドアロン製品として管理する](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)」を参照してください。

## スタンドアロン製品としてのWorkfront Planningでの権限の付与

Workfront Planningでは、次のオブジェクトをスタンドアロン製品として共有できます。

* ワークスペース
* レコードタイプ
* レコード
* ビュー

スタンドアロン製品としてのPlanningでのオブジェクトの共有は、ワークフローパッケージと一緒に購入した場合のPlanningでのオブジェクトの共有と同じです。

詳しくは、[Adobe Workfront Planningのアクセス情報：記事インデックス &#x200B;](/help/quicksilver/planning/access/access-information.md)を参照してください。

<!--

I took this out because there is NO Contributor for true STA: 

### Planning Contributor user experience

>[!IMPORTANT]
>
>Planning Contributor access level is only available for customers that purchase both Workfront Planning and a Workfront Workflow package together. 
>
>If they purchase unequal numbers of packages for the two modules, the Planning Contributor license is read-only. 

When standalone Workfront Planning users purchase a Workflow package, they receive a read-only Planning Contributor license by default. 

For more information, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md).

A user with a Planning Standard access level has the following capabilities: 

* View-only access to Planning data, equivalent to the Contributor license in Workfront.
* Can access the following areas in the Main menu:
    * **Planning**
    * **Requests**
* Can submit requests.
* No access to the Users list.
* No access to Setup or any of its sub-pages.

-->

<!-- 
this was moved from the STA general article - some information is already above - take out here what is not needed or add above: 

## Package overview

The following packages are available for Workfront Planning as a standalone product:

* Select
* Prime
* Ultimate

The following table describes what is included in each package:  

| Capability | Select | Prime | Ultimate |
|---|---|---|---|
| Planning, orchestration, campaign management | ✓ | ✓ | ✓ |
| Unlimited workspaces | ✓ | ✓ | ✓ |
| Records per workspace | 25,000 | 500,000 | 1,000,000 |
| Total records (all workspaces) | 500,000 | 2,000,000 | Unlimited |
| Global Record Types and cross-workspace connections | — | ✓ | ✓ |
| Access to future features at release | Some | Some | Most |

## Licensing overview

Consider the following about Workfront Planning licenses:

* Your organization can purchase Workfront Planning licenses without requiring Workfront or Workflow licenses.
* You can add users to Workfront Planning using the Adobe Experience Platform.

    For more information, see [Manage users](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md). 
* Workfront Planning users are limited to Planning-only capabilities and do not receive access to any Workfront areas or capabilities.

The following access levels are hard-coded in Workfront Planning and cannot be modified: 

* Planning Administrator
* Planning Standard 

>[!IMPORTANT]
>
>In a Workfront Planning context, a user must hold a **Planning Standard** license to access the product. 

For more information, see [Access needed for Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md). 

## How licensing works for customers with a Planning and Workfront combined package

Consider the following if you have both the Workfront Workflow and Planning packages:

* A Planning Contributor read-only license is available for users in Planning. 
* Any Workfront access level (including Light or Contributor) can be paired with either a Planning Standard or Planning Contributor access level, regardless of the Workfront Workflow license type.

    For example, a user with a Workfront Contributor license can still hold a Planning Standard license and have full Planning management capabilities.

### Mixed License access matrix

When a customer has both Planning and Workfront packages, access levels are determined by the combination below:

| Access Type | Planning License | Workflow License | License Origin |
|---|---|---|---|
| Default | Read Only | Workfront Light | Workfront |
| Default | Read Only | Workfront Standard | Workfront |
| Default | Read Only | Workfront Contributor | Workfront |
| Default | Read Only | Workfront External | Workfront |
| Default | Planning Standard | Workfront Contributor | Planning |
| — | Planning Standard | Workfront Light | Either Planning or Workfront |
| — | Planning Standard | Workfront Standard | Either Planning or Workfront |

Consider the following if your organization has purchased Workfront with Planning:

* Adding a new user to Planning or Workfront automatically creates default (read-only) access in the other product.
* You can upgrade the access in the opposite product. For more information, contact your account representative.

### Upgrading from standalone Planning to a Planning with a Workflow package

#### Workfront Planning with a Workfront Workflow package

When you add a Workfront Planning Standalone package to an existing Workflow license, the following changes take effect automatically:

* Planning Administrators are promoted to System Administrators.
* Non-admin Planning users (Standard and Contributor) receive Workflow Contributor licenses.
* All existing Planning data is preserved.
* All newly provisioned Workfront users are auto-assigned Planning Contributor (read-only) licenses.

#### License mapping when you upgrade to a Planning with Workflow package

| Before (Planning Standalone) | After (Workfront + Planning) |
|---|---|
| Planning Administrator | System Administrator |
| Planning Standard | Workflow Contributor |
| Planning Contributor | Workflow Contributor |

Planning and Workflow licenses remain separate after the upgrade. A Planning Standard user can hold a Workflow Contributor license, and a Planning Contributor user can hold a Workflow Standard license — these are assigned independently based on need.

All users receive an email notification when they gain access to the additional Workflow capabilities in Workfront.

-->

<!--
I took out the last column on this table and added above:

| Feature / Access | Planning Administrator | Planning Standard | Planning Contributor |
|---|---|---|---|
| Access level description | Full system access | Can manage workspaces and content | View-only access to Planning data when Planning packages are in unequal numbers to Workflow licenses. This license is not available for Planning as a standalone product.|
| Planning area in the Main Menu | ✔ | ✔ | ✔ |
| Users area in the Main Menu | ✔ | View only |   |
| Requests area in the Main Menu | ✔ | ✔ | ✔ |
| Setup area in the Main Menu | ✔ |   |   |
| Manage Workspaces and their content | ✔ | ✔ |   |
| Submit requests | ✔ | ✔ | ✔ |
| Create or edit users | ✔ |   |   |
| View users list | ✔ | View only |   |
| Setup > Teams | ✔ |   |   |
| Setup > Log In As | ✔ |   |   |
| Setup > Custom Quarters | ✔ |   |   |
| Setup > System > Customer info | ✔ |   |   |
| Setup > System > Preferences | ✔ |   |   |

-->
