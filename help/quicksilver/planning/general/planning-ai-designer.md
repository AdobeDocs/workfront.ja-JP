---
title: Adobe Workfront計画Designerの基本を学ぶ
description: AIを活用したAdobe Planning Designerを使用すると、ワークスペースとデータ構造を簡単に設定できます。 Planning Designerでは、ワークスペースの作成と設定、フィールドと式の定義、レコードの管理、変更履歴の確認、カスタムビューの構築をサポートしています。 Planning Designerは、直接またはAI アシスタントやCX Enterprise Coworkerを通じて使用される場合でも、構造化され、連続性のある情報を構築および管理するための柔軟で強力な環境を提供します。
recommendations: noDisplay, noCatalog
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
exl-id: ba7a4b04-5faa-41b6-86d0-4d0ce946ad1e
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/YZRzcl8ymUo85jplCgKOx-qI83Gqa4CUI6saxfijtec'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1690'
ht-degree: 7%
---
# Adobe Workfront計画Designerの基本を学ぶ

<!--remove the Beta tags in the screen shots on this page when this is released to GA - maybe March 2, 2026-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

>[!IMPORTANT]
>
>Planning Designerは現在、Betaのすべてのユーザーが利用できます。
>
>この記事の情報は、Adobe Workfront の追加機能である Adobe Workfront プランニングに関するものです。
>
>Workfront Planning へのアクセス要件のリストについて詳しくは、[Adobe Workfront Planning へのアクセスの概要](/help/quicksilver/planning/access/access-overview.md)を参照してください。
> 
>Workfront計画の一般的な詳細については、[Adobe Workfront計画の基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)を参照してください。

AIを活用したAdobe Planning Designerを使用すると、ワークスペースとデータ構造を簡単に設定できます。

Planning Designerを使用すると、ワークスペースの作成と設定、フィールドと式の定義、レコードの管理、変更履歴の確認、カスタムビューの構築を行うことができます。

直接使用する場合でも、AI アシスタントやCX Enterprise Coworkerを通じてその機能にアクセスする場合でも、Workfront PlanningのPlanning Designerは、構造化された連続性のある情報を構築および管理するための柔軟で強力な環境を提供します。

Workfront Planningについて詳しくは、次の記事を参照してください。

* [Adobe Workfront計画の一般的な情報と記事インデックス](/help/quicksilver/planning/planning-information.md)
* [Adobe Workfront Planning の基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)
* [Adobe Workfront Planning へのアクセスの概要](/help/quicksilver/planning/access/access-overview.md)

PlanningのAI AssistantおよびCoworkerについて詳しくは、次の記事を参照してください。

* [Adobe Workfront プランニングの AI アシスタントの概要](/help/quicksilver/planning/general/planning-ai-assistant-overview.md)
* [Adobe Workfront計画CX Enterprise Coworkerの概要](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

>[!IMPORTANT]
>
>2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。
>
>AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。
>共同作業者について詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。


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
<p>プランニングパッケージを含む任意のWorkfrontまたはワークフローパッケージ</p>
<p>スタンドアロン製品として購入した場合のあらゆるプランニング</p>
   </td> </tr>
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>Workflow Standard</p> 
   <p>Workfront管理者は、組織のPlanning Designerを有効にする必要があります</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>プランニングライセンス</p></td> 
   <td><p>計画標準</p> 
   <p>Workfront管理者は、組織のPlanning Designerを有効にする必要があります</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>アクセスレベル設定</p></td> 
   <td> <p>ワークフローとPlanning パッケージの両方を持っている場合は、ワークフローとPlanning ライセンスタイプの両方をアクセスレベルに追加する必要があります</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>オブジェクト権限</p></td> 
   <td>   <p>ワークスペースへの権限の管理</a> </p>  
   <p>システム管理者は、作成しなかったワークスペースも含め、すべてのワークスペースに対する権限を持っています。</p>  
   </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>追加要件</p></td> 
   <td>   <p>プランニングDesigner用に署名済みのBeta契約書 </p>

<!--
take this line out when this is removed from beta
-->
</td> 
  </tr> 
</tbody> 
</table>

Workfrontのアクセス要件について詳しくは、[Workfront ドキュメント &#x200B;](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)のアクセス要件を参照してください。

+++

## 組織のPlanning Designerを有効にする

システム管理者は、組織のPlanning Designer Betaを有効にできます。 この設定をオンにすると、Workfront インスタンスの全員が計画領域でDesignerの計画機能を表示できるようになります。

1. Workfront管理者としてログインします。
1. **メインメニュー** ![&#x200B; メインメニューアイコン &#x200B;](assets/main-menu-shell.png)をクリックし、**セットアップ**&#x200B;をクリックします。
1. （オプション） **システム** > **環境設定** > **AI環境設定**&#x200B;に移動します。
1. （オプション） **AIを有効にする**&#x200B;をオンにします。
1. （必須）有効になっていない場合は、**AI ベータ版**&#x200B;へのオプトイン設定を有効にします。
1. （必須）有効になっていない場合は、**Planning Designer**&#x200B;設定を有効にします。

   >[!NOTE]
   >
   >ベータ版のPlanning Designerを使用する場合、AI契約に同意する必要はありません。
   >
   >AI ベータ版&#x200B;**のオプトインと**&#x200B;計画Designer **のオプションはデフォルトでオンになっていますが、計画Designerを使用するには、Beta契約書に同意する必要があります。**

   ![&#x200B; システム環境設定でDesigner設定を計画しています](assets/ai-preferences-with-planning-designer-accepted-agreement.png)。

1. （条件付き、必須）Beta契約書に同意していない場合は、**Beta契約書を確認**&#x200B;して契約書を読み、**同意**&#x200B;をクリックします。

1. 「**保存**」をクリックします。

   ワークスペースを作成または編集するためのPlanning Designer機能が、組織内のPlanningにアクセスできるすべてのユーザーで使用できるようになりました。

<!--

## Turn off the Planing Designer for your organization

After your Workfront administrator accepts the AI Assistant agreement, the Planning Designer is turned on for everyone in your organization, by default. 

To turn it off: 

1. Log in to Workfront as a System Administrator. 
1. Click **Main Menu** ![Main menu icon](assets/main-menu-shell.png) in the upper-left corner of the screen, then click **Setup**.
1. Click **System** >  in the left panel, then go to the **AI preferences** area.
1. Turn off the **Planning Onboarding** setting.
1. Click **Save**.

    This removes the Planning Designer for all users in the system.

-->

<!--

## Enroll in the Closed Beta program for the Planning Designer

Currently, you can request to participate in the Closed Beta program for the Planning Designer by sending us an email to sargism@adobe.com.

After we receive the email, our Engineering team will turn on the Planning Designer in your Workfront instance. 

>[!IMPORTANT]
>
>Your company must first accept the AI Assistant agreement before the Planning Designer is available in your system. 

-->

## Planning Designerに関するフィードバックの送信

ベータプログラム中に、Planning Designerに関するフィードバックを送信できます。

1. Workfrontにログインし、左上隅の&#x200B;**メインメニュー** アイコン ![行メインメニュー](assets/lines-main-menu.png)をクリックしてから、**計画**&#x200B;をクリックします。

   **計画**&#x200B;領域が開きます。

1. 「**AIを使用して作成**」をクリックします。<!--update this tag name when they change it-->

   **計画Designer** ウィンドウが開きます。

1. ページの下部にある&#x200B;**フィードバックを送信**&#x200B;をクリックします。
1. 提供されたスペースにフィードバックを追加し、**送信**&#x200B;をクリックします。
ご意見はエンジニアリングチームと製品チームに送信されます。

## Planning Designerに関する考慮事項

* Planning Designerにアクセスする前に、AI契約書を有効にする必要はありません。

* Planning Designerにアクセスするには、Beta契約書に署名する必要があります。

<!--
Sargis and Ashot  said these are not required: 

* To use the Planning Designer, you first need to enable AI for your organization. The following must be in place for the AI features to be available to everyone in your organization:

    * Workfront must make the AI features available for your organization.

        For details, see [Prerequisites to AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant).
    * After Workfront makes the AI features available for your organization, the main Workfront administrator can access it. 

        For information, see [Configure basic information for your system](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md). 
    * The Workfront administrator must accept the Gen AI agreement, and then turn on AI and the Planning Designer for your organization. 

        For more information, see [Enable or disable AI Assistant](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md). 

-->

* Workfront管理者は、組織のPlanning Designerを有効にする必要があります。 この後、デフォルトでは、すべてのユーザーがPlanning Designerを使用できます。
* 組織がAI契約書に署名している場合、計画領域でAI アシスタントを使用すると、計画Designerで実行されたアクションもAI アシスタントで実行できます。
* また、CX Enterprise Coworkerを使用して同様の機能にアクセスすることもできます。
* 計画領域でAI アシスタントまたは同僚が実行するアクション、または計画Designerが実行するアクションは、Workfront計画の権限およびWorkfront アクセスレベルのコンテキストに含まれます。

  詳しくは、次の記事を参照してください。

  * [Adobe Workfront プランニングでの共有権限の概要](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Adobe Workfront プランニング使用時のライセンスタイプの概要](/help/quicksilver/planning/access/license-type-overview.md)

* AI アシスタント、同僚、またはユーザーの代わりにPlanning Designerによって行われた変更は、レコードの履歴パネルで追跡されます。

* 計画Designerによって行われたアクションは永続的であり、元に戻せない可能性があります。 例えば、フィールドの削除を元に戻すことはできません。 Designerが提案したすべての措置を承認する前に再検討する。

  >[!IMPORTANT]
  >
  >Planning Designerを使用してオブジェクトを作成、更新または削除する場合、取り消せないアクションに対してのみ確認を求めるプロンプトが表示されます。 例えば、レコードタイプやワークスペースの削除は元に戻せません。 レコードの削除は行われません。 Planning Designerは、レコードタイプまたはワークスペースを削除する場合にのみ、確認を求めます。

* Planning Designerを使用してワークスペースとレコードタイプを作成すると、ビューとフィールドも自動的に作成されます。

## Planning Designerで現在使用できる機能

Planning Designer、またはAI AssistantまたはCoworkerのいずれかを使用して、次のいずれかのアクションを実行できます。

* ワークスペースの作成と設定

* ワークスペースの編集

* グローバルなレコードタイプの定義やワークスペースへの追加など、レコードタイプを作成します

* フィールドまたは数式フィールドのデザイン

* レコードの作成、削除、複製、復元

* レコードのフィールドを編集、更新、追加する

* レコードを他のレコードにリンク

* アクセス レコードの変更履歴

* カスタムビューの構築

* ドキュメントを読み込んでレコードを作成する

  例えば、組織図の画像を社内にアップロードし、その画像をもとにPlanning Designerでワークスペースを作成できます。

  読み込んだドキュメントからオブジェクトを作成できるのは、Planning Designerのみで、AI アシスタントでは使用できません。

  >[!IMPORTANT]
  >
  >.XLSX ファイル形式はサポートしていますが、Planning Designerを使用した大規模なレコード読み込みには使用できません。
  >現時点でかなりの数のレコードをインポートする必要がある場合は、Planningで使用可能な手動機能を使用してインポートすることをお勧めします。
  >
  >詳しくは、[CSVまたはExcel ファイルから情報を読み込んでレコードを作成](/help/quicksilver/planning/records/import-file-to-create-records.md)を参照してください。
  >ファイルタイプの制限については、[AIによるフォーム入力を使用してプロンプトまたはドキュメントを使用してリクエストを入力する](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md)の「 アップロードしたドキュメントに基づいて提案を取得する」セクションを参照してください。


  <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

## Planning Designerを使用したオブジェクトの作成または更新

Workfront Planningでは、特に指定がない限り、Planning Designer、AI Assistant、Coworkerのいずれかを使用してオブジェクトを作成または更新できます。

>[!TIP]
>
>同じワークスペースの作成を開始する前に、既存のワークスペースを検索することをお勧めします。 ワークスペースが既に存在する場合、Planning Designerにエラーメッセージが表示されることがあります。


1. Workfrontにログインし、左上隅の&#x200B;**メインメニュー** アイコン ![行メインメニュー](assets/lines-main-menu.png)をクリックしてから、**計画**&#x200B;をクリックします。

   **計画**&#x200B;領域が開きます。<!--update screen shot when they change the name of the button-->

   ![&#x200B; ワークスペースページの「AIを使用して作成」ボタン &#x200B;](assets/design-with-ai-button-on-workspaces-page.png)

1. 「**AIを使用して作成**」または「**ワークスペースを作成**」をクリックし、上部のプロンプトウィンドウを使用して、作成するワークスペースの種類を指定します。<!--update this when they change it to Generate with AI-->

   **計画Designer** ウィンドウが開きます。<!--remove the Beta tag here when this removes from Beta-->

   ![Designer ウィンドウの計画](assets/planning-designer-window.png)

1. 提供されたスペースで、Planning Designer AI アシスタントのプロンプトを入力し始め、完了したら「Enter」をクリックします。

   <!--add screen shot-->

   例えば、次のようなプロンプトを入力できます。

   * 5つのレコードタイプを含むワークスペースを作成して設定し、キャンペーンを管理できます

   * 今年度の各月のマーケティング施策の作成

   * マーケティングデザインワークスペースのステータスのキャンペーンフィールドを追加します

   * ステータスが「古い」のすべてのレコードを削除

   * すべての計画キャンペーンをアクティブのステータスに更新します

   * マーケティングデザインワークスペースでキャンペーンをペルソナに接続すると

   * 「バレンタインデー」キャンペーンの変更履歴の表示

   * マーケティングデザインワークスペースでキャンペーンのタイムラインビューを構築する

   * ドキュメントを読み込んでレコードを作成します。 読み込んだドキュメントからレコードを作成できるのは、Planning Designerのみで、AI アシスタントでは使用できません。

   <!--* Generate thumbnail and over image for a record (not available yet, maybe Q2) -->

1. 応答が成功したら、プロンプト領域に表示されるリンクに従って、リクエストのオブジェクトを作成、更新、レビューします。

   オブジェクトの作成に同意すると、変更内容がプロンプト領域の右側に表示されます。

   ワークスペース、レコードタイプ、フィールド、ビュー、レコードは、プロンプトの右側にあるプレビュー領域で表示できます。

   >[!TIP]
   >
   >確認を必要とせずに、すぐに作成されるオブジェクトもあります。

1. （オプション）追加のプロンプトを入力して、オブジェクトをさらに編集します。
1. （オプション）「**プレビュー画面を表示または非表示にする**」アイコン「![&#x200B; プレビュー画面を表示または非表示にする](assets/hide-show-preview-screen-in-planning-designer.png)」をクリックして、右側のプレビュー画面を開いたり閉じたりします。
1. **新しいタブでワークスペースを開くアイコン** ![新しいタブでワークスペースを開くアイコン &#x200B;](assets/open-workspace-on-new-tab-icon.png)をクリックして、新しいタブで更新しているワークスペースを開きます。
1. **閉じる** アイコン **X**&#x200B;をクリックして、プランニング Designerを閉じ、ワークスペース エリアを開きます。
1. （オプション）ワークスペースを編集するには、次のいずれかの操作を行います。

   * ワークスペースを開き、手動で変更します。 詳しくは、[ワークスペースの編集](/help/quicksilver/planning/architecture/edit-workspaces.md)を参照してください。
   * ワークスペースを開き、**AIで編集**&#x200B;をクリックします。 これでPlanning Designerが開きます。 上記の手順を繰り返して、AIを使用し、ワークスペースをさらに変更します。


