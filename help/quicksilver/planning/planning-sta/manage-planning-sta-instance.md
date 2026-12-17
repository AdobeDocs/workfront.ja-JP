---
title: スタンドアロン製品としてのAdobe Workfront Planningのインスタンスの管理
description: この記事では、Adobe Workfront Planningの環境設定と顧客の情報を管理する方法について説明します。この記事では、組織がスタンドアロン製品を購入した場合の環境設定と顧客の情報の管理方法について説明します。
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 8%
---

# Adobe Workfront Planningのインスタンスをスタンドアロン製品として管理する

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>ここでは、スタンドアロン製品として購入した場合のAdobe Workfront計画について説明します。 Workfront Workflow パッケージを購入しておらず、Adobe Workfront Planningのみのパッケージを購入した場合は、この記事を参照してください。
>
>Workfront パッケージと一緒に購入した場合のAdobe Workfront計画について詳しくは、[Adobe Workfront計画の基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)を参照してください。

<span class="preview">このページでハイライト表示されている情報は、まだ一般に利用できない機能を示します。 すべてのユーザーのプレビュー環境でのみ使用できます。 リリースからプレビューの後、高速リリースを有効にしたお客様は、同じ機能を毎月実稼動環境でも使用できます。</span>

<span class="preview">迅速リリースについて詳しくは、[組織での迅速リリースを有効または無効にする](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。</span>

Workfront Planning Administratorでは、Adobe Workfront Planning インスタンスを管理できます。

他のユーザーとしてログインするだけでなく、Workfront Planningに対して次の設定を行うことができます。

* [カスタム四半期または<span class="preview">日付とイベント </span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [顧客情報](#configure-customer-info)
* [環境設定](#configure-your-systems-preferences)
* チーム

  詳しくは、「[Adobe Workfront Planningのチームをスタンドアロン製品として管理する](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)」を参照してください。
* ユーザー

  詳しくは、「[Adobe Workfront Planningでスタンドアロン製品としてユーザーを管理する](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)」を参照してください。

Workfront Planningをスタンドアロン製品として設定することは、Adobe Workfrontの一部の設定と同様です。 ただし、Workfront Planningで利用できる情報には制限があります。

## アクセス要件

+++ 展開して、この記事の機能のアクセス要件を表示します。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront計画パッケージ</p></td> 
   <td> 
<p>任意のWorkfront計画をスタンドアロンパッケージとして</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>計画管理者</p>
   </td> 
  </tr>

</tbody> 
</table>

Workfront as a スタンドアロンパッケージに必要なアクセスについて詳しくは、[&#x200B; スタンドアロン製品としてのAdobe Workfront Planningに必要なアクセス &#x200B;](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md)を参照してください。
+++    

## 別のユーザーとしてのログイン

Planning管理者は、別のユーザーとしてログインして、問題をトラブルシューティングできます。 Workfront Planningで別のユーザーとしてログインする方法は、Workfrontで別のユーザーとしてログインする方法と似ています。

別のユーザーとしてログインするには：

1. Workfront Planningにシステム管理者としてログインします。
1. **メインメニュー** アイコン ![&#x200B; メインメニュー](assets/main-menu-shell.png)をクリックします。
1. 「**別名でログイン**」をクリックします。

詳しくは、[別のユーザーとしてのログイン](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md)を参照してください。


## 日付とイベントの設定

システムのカスタム四半期、カスタム週、<span class="preview">休日、およびカスタムイベントを設定できます。 レコードのタイムラインビューで使用できるようになります。</span>

カスタム四半期、週、祝日およびイベントを設定するには：

1. Workfront Planningにシステム管理者としてログインします。
1. **メインメニュー** アイコン ![&#x200B; メインメニュー](assets/main-menu-shell.png)をクリックします。
1. 「**日付とイベント**」をクリックし、次のいずれかを選択します。

   * **カスタム四半期**：組織の四半期がカレンダー日以外の特定の基準（営業日や買い物日など）に基づいている場合は、カスタム四半期を作成することをお勧めします。

     Workfront Planning インスタンスには、最大100四半期まで設定できます。 タイムラインビューでは、これらのカスタム四半期を使用できます。

     Workfront Planningでのカスタム四半期の設定は、Workfrontでのカスタム四半期の設定と同様です。

   <div class="preview">

   * **地域の祝日**：組織のカレンダーに祝日を追加できます。
   * **カスタムイベント**：チームの可用性に影響を与える可能性のある、組織固有のイベントを追加できます。

     詳しくは、[Adobe Workfront Planningのカスタム四半期の設定](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md)を参照してください。

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## お客様情報の設定

Adobe Workfront Planning製品の設定の一環として、設定の「顧客情報」セクションで組織に関する詳細を管理できます。

Workfront Planningの「顧客情報」セクションの設定は、Workfrontでの設定と同様です。

1. Workfront Planningにシステム管理者としてログインします。
1. **メインメニュー** アイコン ![&#x200B; メインメニュー](assets/main-menu-shell.png)をクリックします。
1. 「**システム**」をクリックし、「**顧客情報**」をクリックします。

   詳しくは、[システムの基本情報の設定](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md)を参照してください。


## システムの環境設定

計画管理者は、Workfront計画システムの環境設定を行うことができます。

「設定」の「システム環境設定」領域で行った変更は、システム内のすべてのユーザーと、Workfront Planningでのユーザーの体験に影響を与えます。

Workfront計画中にシステム環境設定をスタンドアロン製品の実装として設定し、その後に再検討する場合にのみ行うことをお勧めします。

Workfront計画システム環境設定の設定は、Workfrontでの設定と同様です。

1. Workfront Planningにシステム管理者としてログインします。
1. **メインメニュー** アイコン ![&#x200B; メインメニュー](assets/main-menu-shell.png)をクリックします。
1. 「**システム**」をクリックし、「**環境設定**」をクリックします。

   詳しくは、[&#x200B; システム環境設定の設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)を参照してください。

