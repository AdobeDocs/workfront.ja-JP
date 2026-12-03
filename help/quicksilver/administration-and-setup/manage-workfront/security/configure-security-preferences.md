---
user-type: administrator
product-area: system-administration;user-management;setup
navigation-topic: security
title: システム環境設定
description: Adobe Workfront管理者は、セキュリティ設定など、Workfront システムの環境設定を行うことができます。
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: f92ceed7-b191-425b-9fff-1b0947f32db8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/46D3BBajFk39FP-dMDk0SuSSGM5nYPKas11Bs159R9Y'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 79d16240fafd23700fc6dcfb297aad66747ad7cc
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 30%
---
# システム環境設定を指定

<!--
DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.</p>
-->

<!--Audited: 05/2024-->

{{preview-fast-release-general}}

{{important-admin-console-onboard}}

Adobe Workfront管理者は、次のようなWorkfront システムの環境設定を行うことができます。

* モバイルアプリやその他の統合アプリケーションから Workfront にアクセス
* Iframe への Workfront の埋め込みルール

システム環境設定で行った変更は、システム内のすべてのユーザーと、Workfront でのユーザーのエクスペリエンスに影響します。

Workfront の実装中にシステム環境設定を指定し、後で再度アクセスすることをお勧めします。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td><p>任意</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td><p>標準</p><p>プラン</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>Workfront 管理者である必要があります。</p> </p> </td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## システム環境設定を指定

{{step-1-to-setup}}

1. 左側のパネルで、**システム**／**環境設定**&#x200B;をクリックします。

1. 組織の設定を確定するには、以下のフィールドのいずれかを選択します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
         <td role="rowheader"> <p>迅速リリースプロセスを有効にする</p> </td> 
         <td>四半期ごとのリリースの代わりに、組織の毎月の Workfront リリースを有効にできます。</p><p>迅速リリースプロセスについて詳しくは、<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md" class="MCXref xref">組織での迅速リリースを有効化または無効化</a>を参照してください。</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader"> <p>iframeへのWorkfrontの埋め込みを許可</p> </td> 
         <td>Iframe に Workfront を埋め込むことができます。<p>このオプションはデフォルトでは無効になっています。</p><p><b>重要</b>：Iframe で web ベースのアプリケーションを表示すると、アプリケーションでクリックジャックのセキュリティの脆弱性の問題が生じやすくなります。</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader">Office 365 アドインで SAML 2.0 認証を許可する</td> 
         <td> <p>Workfrontが SAML 2.0 シングルサインオンソリューションと統合されている場合、Workfront を Office 365 アドイン用にのみ Iframe に埋め込むことができます。 </p> <p>このオプションは、デフォルトで有効になっています。</p> <p><b>メモ</b>：上記のオプション「<strong>Iframe への Workfront の埋め込みを許可</strong>」を有効にする場合、オプション「<strong>Office 365 アドインでの SAML 2.0 認証を許可</strong>」が有効になり、グレー表示になります。</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">外部ページ URL を作成する際に、セッション情報の使用を有効にします。</td> 
         <td> <p>ユーザーがダッシュボードに外部ページを追加する際に、ユーザーがサイトのセッション ID 情報を使用できるようにします。</p> <p>このオプションは安全ではなく、デフォルトでオフになっています。 統合には、代わりに OAuth を使用することをお勧めします。</p> <p>ダッシュボードへの外部ページの追加について詳しくは、<a href="../../../reports-and-dashboards/dashboards/creating-and-managing-dashboards/embed-external-web-page-dashboard.md" class="MCXref xref">外部 web ページをダッシュボードに埋め込み</a>を参照してください。</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">Workfrontのモバイルアプリケーションを使用して</td> 
         <td> <p>モバイルアプリへのアクセスを許可します（iPadおよびモバイルアプリの場合はWorkfront ビュー）</p> <p>このオプションは、デフォルトで有効になっています。 </p> <p>Workfront View について詳しくは、<a href="../../../workfront-basics/mobile-apps/using-workfront-view/use-workfront-view.md" class="MCXref xref">Adobe Workfront View を使用</a>を参照してください。 モバイルアプリについて詳しくは、<a href="../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/use-the-mobile-app.md" class="MCXref xref">Adobe Workfront モバイルアプリの使用：記事インデックス </a>を参照してください。</p> </td> 
        </tr> 
        <tr> 
      <td role="rowheader"> <p>メールアドレスを使用して、Workfront アカウントを持たないユーザーと共同作業</p> </td> 
      <td>Workfront ユーザーは、名前の代わりにメールアドレスを含めることにより、Workfront アカウントを持たないユーザーと特定の項目を共有できます。 ユーザーは、メールアドレスを使用して、以下の項目を外部ユーザーと共有できます。
       <ul>
        <li>ドキュメント<br></li>
        <li>ドキュメントリクエスト<br></li>
        <li>ドキュメントの承認</li>
        <li>カレンダー</li>
       </ul><p>このオプションは、デフォルトで有効になっています。</p> <p><b>重要</b>：このオプションが無効になっている場合、外部ユーザーのアクセスレベルはWorkfront インスタンスで使用できません。 詳しくは、<a href="../../../administration-and-setup/add-users/access-levels-and-object-permissions/default-access-levels-in-workfront.md" class="MCXref xref">ビルトインのアクセスレベル</a>を参照してください。</p> </td> 
     </tr> 
     <!--
     <tr> 
      <td role="rowheader">Require external users to register with a password</td> 
      <td> <p>Requires external users to register before they are able to view items in Workfront. By default, this option is disabled. When you enable this option, people without a Workfront account who are included in certain updates by their email address, will be prompted to create an account before they can view the item they are included on. This creates an External User account for them.</p> <p>This option is disabled by default.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log users out after</td> 
      <td> Lets you specify when a user is logged out of Workfront, after a period of inactivity. By default, users are logged out after 8 hours of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log mobile users out after </td> 
      <td>Lets you specify when a user is logged out of the Workfront application, after a period of inactivity. By default, users are logged out after 7 days of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr>
     -->
     <tr> 
      <td role="rowheader">ヘルプ URL</td> 
      <td>メインメニューヘルプアイコンの内部カスタムヘルプサイトを定義できます。 詳しくは、<a href="/help/quicksilver/administration-and-setup/customize-workfront/brand-workfront/configure-custom-help-url.md"> カスタムヘルプ URLの設定</a>を参照してください。</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">アクセスレベル内の自動アップグレードを無効にする</td> 
      <td>コントリビューターのアクセスレベルの自動アップグレードプロセスを無効にすることができます。 この設定をオンにすると、承認決定制限を超えたコントリビューターライセンスのユーザーは、管理者が手動で新しいライセンスにアップグレードする必要があります。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">優先度ワークリストを有効にする </td> 
      <td>ユーザーの優先度ワークリストエクスペリエンスを有効または無効にすることができます。 Workfrontには引き続き「優先度」アイコンが表示されますが、この機能にはアクセスできません。 優先度について詳しくは、<a href="/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-preview-sandbox-environment.md">優先度の基本を学ぶ</a>を参照してください。</td> 
     </tr>
     <tr>
      <td>一括編集で常に必須フィールドを適用</td>
      <td><p>オブジェクトを一括編集する際に、必須フィールドに情報を強制的に入力するかどうかを選択できます。</p> <p>このオプションを選択した場合、一括編集モードで保存する前に、必須フィールドに値を指定する必要があります。 必須フィールドに選択した1つ以上の一括オブジェクトの値がない場合、保存は許可されません。</p> <p>このオプションを選択しない場合、必須フィールドは、ユーザーがフィールドを変更した場合にのみ適用されます。 フィールドが変更されない場合、そのフィールドはオプションとして扱われ、検証されません。</p></td>
     </tr>
     <tr>
      <td><span class="preview">一括編集での詳細表示ロジックを有効にする</span></td>
      <td><span class="preview"><p>オブジェクトの一括編集時に高度な表示ロジックを適用するかどうかを選択できます。 （このオプションは、高度な表示ロジックにのみ適用されます。 このロジックタイプにアクセスするには、組織がWorkflow Prime以上のパッケージに属している必要があります）。</p> <p>このオプションを選択すると、オブジェクトの一括編集中に高度な表示ロジックが評価され、適用されます。 設定されたルールと条件にもとづいて、フィールドの表示と動作を動的に制御します。</p> <p>このオプションを選択しない場合、一括選択したオブジェクトのフィールドにロジックは適用されません。</p></span></td>
     </tr>
     <tr>
      <td role="rowheader">Admin Console で作成されたユーザーのアクセスレベル</td>
      <td>Adobe Admin Consoleを通じてWorkfrontで作成されたユーザーに自動的に割り当てるデフォルトのアクセスレベルを選択できます。 デフォルトを設定しない場合、これらのユーザーは引き続きコントリビューターまたはリクエスターのアクセスレベルを受け取ります。 システム管理者と外部ユーザーのアクセスレベルはデフォルトでは使用できません。この設定は、Workfront Planningをスタンドアロン製品として持つ組織では使用できません。<p><b> メモ </b>: アクセス レベルがこの既定に設定されている間は、削除できません。 デフォルトのアクセスレベルを削除するには、まず別のデフォルトのアクセスレベルを選択します。</p></td>
     </tr>
     <tr> 
      <td role="rowheader">ストレージの環境設定 </td> 
      <td>このセクションでは、Adobe クラウド環境設定を有効にすることができます。 組織全体または特定のグループに対して、Adobe クラウドストレージを有効または無効にできます。 
      <p>次の情報を更新します。</p>
      <ul><li><b> デフォルト </b>：従来のWorkfront ストレージまたはAdobe クラウドストレージを選択</li>
      <li><b> ストレージ プロバイダー</b>の選択を許可します。これにより、Workfront オブジェクトを作成する際に、2つのストレージ タイプから選択できます。</li>
      <li><b>適用先</b>: デフォルト設定を組織全体に適用するか、特定のグループに適用するかを選択します</li>
      <li><b>Adobe クラウドストレージに変換するSelect ポートフォリオ </b>:Workfront レガシーストレージからAdobe クラウドストレージに自動変換するSelect ポートフォリオ。 システム環境設定を保存すると、ポートフォリオが変換されます。</li></ul>     
    Adobe クラウドストレージについて詳しくは、<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-esm.md">組織のAdobe クラウドストレージを有効にする</a>を参照してください。</td></tr>
    <tr> 
      <td role="rowheader">アドビクラウドストレージに変換するポートフォリオを選択 </td> 
      <td>既存の従来のWorkfront ストレージポートフォリオをAdobe クラウドストレージに変換できます。 詳しくは、<a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/convert-portfolios-to-acs.md">従来のポートフォリオをAdobe クラウドストレージに変換</a>を参照してください。</td> 
     </tr>
     <tr> 
      <td role="rowheader">AI を有効化 </td> 
      <td>AI環境設定エリアの設定をオンにすると、AI アシスタントを含むAIを有効にできます。 <p><b> メモ </b>: AIを有効にするには、組織が特定の要件を満たしている必要があります。 要件を含むAIの詳細については、<a href="/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md">AI アシスタントの概要</a>を参照してください。</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">AI フォームの入力 </td> 
      <td>Aiを活用してフォーム入力を自動化する機能を提供します。 詳しくは、<a href="/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md">AIを活用したフォーム入力を使用して、プロンプトまたはドキュメントを使用してリクエストを入力する</a>を参照してください。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">リクエストフォームのインテリジェントなオートコンプリート </td> 
      <td>以前のリクエストデータに基づいてリクエストフォームを自動補完する機能を有効にすることができます。 フォームの自動入力について詳しくは、<a href="/help/quicksilver/manage-work/requests/create-requests/autofill-suggestions-from-previous.md">以前のデータからのリクエストの自動入力</a>を参照してください。</td> 
     </tr>
     <tr> 
      <td role="rowheader">AI Betas のオプトイン </td> 
      <td>現在BetaにあるAI機能を有効にすることができます。 このオプションを有効にする場合は、有効にするAI Beta機能を選択できます。 各AI Beta機能の詳細については、その機能の横にある情報アイコンをクリックしてください
    <tr> 
      <td role="rowheader">Planning デザイナー</td> 
      <td>これは、Workfront Planning パッケージを購入したお客様のみが使用できます。 この設定を有効にすると、Planning Designerを使用してワークスペースを作成および編集できるようになります。 詳しくは、「<a href="/help/quicksilver/planning/general/planning-ai-designer.md">Adobe Workfront計画Designerの基本を学ぶ</a>」を参照してください。</td> 
     </tr>
     <tr> 
      <td role="rowheader">読み取り専用 MCP ツール</td> 
      <td>Workfront MCP サーバーは、Workfront データに対して、プロジェクト、タスク、その他の項目の検索や一覧表示などの読み取りアクションを実行できます。 このオプションは、デフォルトで有効になっています。<p>Workfront MCP サーバーについて詳しくは、<a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">Adobe Workfront MCP サーバーの設定</a>を参照してください。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">MCP ツールを書き込む</td> 
      <td>Workfront MCP サーバーがWorkfront データに対して作成、更新、および削除アクションを実行できるようにします。 このオプションはデフォルトでは無効になっています。<p>Workfront MCP サーバーについて詳しくは、<a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">Adobe Workfront MCP サーバーの設定</a>を参照してください。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">認証済みのリダイレクト URL</td> 
      <td>カスタム AI エージェント プラットフォームを介して接続する、組織のMCP エージェントのログインを完了できるコールバック（リダイレクト） URLを制御します。<p>MCP サーバーのリダイレクト URLを追加する方法については、この記事の「<a href="#add-or-remove-an-authorized-redirect-url">許可されたリダイレクト URLを追加または削除する</a>」を参照してください。</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">テスト環境</td> 
      <td>Workfront テスト環境にアクセスできます。 詳しくは、<a href="/help/quicksilver/workfront-basics/priorities/get-started-with-priorities.md">Adobe Workfront のプレビューサンドボックス環境</a>を参照してください。</p></td> 
    </tbody> 
   </table>

1. 「**保存**」をクリックします。

   ここに保存した変更は、Workfrontのすべてのユーザーと、システムを外部ユーザーとして操作するユーザーのエクスペリエンスに影響します。

## 承認済みリダイレクト URLの追加または削除

許可されたリダイレクト URLを使用すると、OAuth コールバック URLが組織に固有のカスタム AI エージェント型プラットフォーム（接続またはテナント IDを含むURLなど）を接続できます。

許可されたリダイレクト URLが必要になる可能性があるタイミングについて詳しくは、[Adobe Workfront MCP サーバーの設定](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md)の「[OAuthとの接続](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md#connect-with-oauth)」を参照してください。

+++ MCP用に許可されたリダイレクト URLを管理するための手順ごとの手順を表示するには、を展開します。

URLを追加するには：

1. まだシステム環境設定ページを開いていない場合は、Workfrontの左上隅にある&#x200B;**メインメニュー** アイコンをクリックし、**設定**&#x200B;をクリックしてから、左側のパネルで、**システム** > **環境設定**&#x200B;をクリックします。
1. **MCPの環境設定**&#x200B;領域で、**承認済みリダイレクト URL**&#x200B;の横にある「**URLを管理**」をクリックします。
1. 統合を識別するには、**Label**&#x200B;を入力します。
1. コールバック **URL**&#x200B;を入力します。
1. 「**追加**」をクリックします。
1. 「**保存**」をクリックします。
1. URLを削除するには、**URLの管理**&#x200B;を開いてエントリを削除し、**保存**&#x200B;をクリックします。 これは、関連する統合が廃止または侵害された場合に必要になる場合があります。

>[!IMPORTANT]
>
>コールバック URLは、任意のURL パラメーターを含め、正確に一致する必要があります。 Workfrontでは、カスタムコールバック URLのワイルドカードまたはプレフィックスマッチングはサポートされていません。

+++

