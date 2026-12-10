---
title: Adobe Workfront計画AI アシスタントの概要
description: AI アシスタントを使用して、現在のページコンテキストとレコード構造にもとづいて、レコードを生成、更新、削除できます。 ユーザーのコマンドとAIによるコマンドの実行が連携して、AIによる変更が環境に正確に反映されるようにします。
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 53f57953-fb9f-47ef-be18-a7164c844682
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/3I5y7eTZml-nkAiAYnBFuaw72DyXgNG12D-EVYVourA'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1006'
ht-degree: 8%
---
# Adobe Workfront Planning の AI アシスタントの概要

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

AI アシスタントを使用すると、現在のページコンテキストに基づいて、Adobe Workfront Planningのレコードやその他のオブジェクトを変更または更新できます。

ユーザーのコマンドとAIによるコマンドの実行が連携して、AIによる変更が環境に正確に反映されるようにします。

>[!IMPORTANT]
>
>2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。
>
>AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。
>
>Coworkerは現在、ヘルスケア、金融、その他の機密データを扱う業界の組織には利用できません。
>
>CX ENTERPRISE COWORKERのローンチ前にAI契約に同意した企業は、AI アシスタントを利用できます。
>
>次の記事も参照してください。
>
>* Workfrontの共同作業者向け情報：[WorkfrontのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)
>
>* Workfront Planningの共同作業者向けの詳細：[Adobe Workfront Planning CX Enterprise Coworkerの概要](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)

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
<p>プランニングパッケージを含む任意のWorkfrontまたはワークフロー</p>
または
<p>スタンドアロン製品として購入された場合の任意のプランニング・パッケージ</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Adobe Workfront プラン</p></td> 
   <td><p>標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe計画ライセンス</p></td> 
   <td><p>標準</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>アクセスレベルの設定</p></td> 
   <td>  
     <p>AI アシスタントへのアクセスを許可するには、管理者が次の操作を行う必要があります。</p>
   <ul>
   <li><p>ワークフローとプランニングパッケージの両方を持っている場合は、ワークフローとプランニングライセンスタイプの両方をアクセスレベルに追加します</p></li>
   <li><p>アクセスレベルで「Workfront AI アシスタント設定を無効にする」の選択を解除します</p></li></ul>

</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>オブジェクト権限</p></td> 
   <td>   <p>ワークスペースへの権限の管理</a> </p>  
   <p>システム管理者は、作成しなかったワークスペースも含め、すべてのワークスペースに対する権限を持っています。</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>システム設定</p></td> 
   <td>   <p>Workfront管理者は、設定の「システム環境設定」エリアで「AIを有効にする」設定を選択し、AI アシスタントにアクセスできるようにAIに署名する必要があります</p>  
    </td> 
  </tr> 
</tbody> 
</table>

Workfrontのアクセス要件について詳しくは、[Workfront ドキュメント &#x200B;](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)のアクセス要件を参照してください。

+++


## AI アシスタントに関する考慮事項

* AI アシスタントは、社内のユーザーが利用できるようにする前に、組織で有効にする必要があります。

  詳しくは、[AI アシスタントの概要](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)を参照してください。

* Workfrontが組織のエージェントを有効にした後、メインのWorkfront管理者が使用できるようになります。 詳しくは、[&#x200B; システム環境設定の設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)を参照してください。

* Workfront管理者は、他のすべてのユーザーに対してAI アシスタントを有効にする必要があります。 詳しくは、[AI アシスタントの有効化または無効化](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)を参照してください。

* AI アシスタントは、各ページのコンテキストで動作します。 AI アシスタントに対して送信するリクエストは、開いているページで使用可能な機能を参照する必要があります。

* 計画領域でAI アシスタントによって実行されるアクションは、Workfront計画の権限とWorkfront アクセスレベルのコンテキストにあります。 詳しくは、次の記事を参照してください。

  * [Adobe Workfront プランニングでの共有権限の概要](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [Adobe Workfront プランニング使用時のライセンスタイプの概要](/help/quicksilver/planning/access/license-type-overview.md)

* ユーザーに代わってAI アシスタントが行った変更は、レコードの履歴パネルで追跡されます。

* AI アシスタントによるアクションは永続的であり、元に戻せない可能性があります。 例えば、フィールドの削除を元に戻すことはできません。 AI アシスタントが提案したすべてのアクションを承認する前に確認します。

* AI アシスタントを通じてオブジェクトを作成、更新、削除する場合、AI アシスタントは意図されたアクションを表示し、確認を求めます。 その後、アクションを確認またはキャンセルできます。

## AI アシスタントで現在利用可能な機能

現在、AI アシスタントはWorkfrontの計画領域で次のページで利用できます。

* Workspace page
* レコードタイプページ
* レコードページ

現時点では、AI アシスタントを使用して次のアクションを実行できます。

* レコードの検索： 任意のレコードフィールドに含まれる情報で検索できます。
* レコードを作成します。 新しいレコードへのリンクを含むIDは、レコードの作成後に表示されます。 日付や説明など、作成プロセス中に更新するフィールドを指定できます。
* アップロードしたドキュメントに基づいてレコードを作成します。 Workfrontは、AI アシスタントで次のドキュメントフォーマットをサポートしています。

  PPTX、PDF、DOCX、XLSX、PPT、DOC、TXT、およびほとんどの画像フォーマット
* 画面に表示されるレコードのフィールドを更新する
* レコードの削除
* 削除したレコードを復元


## Workfront PlanningのAI アシスタントを探す

>[!NOTE]
>
>組織がCX Enterprise Coworkerへのアクセス権を持っている場合、Coworkerの検索はAI アシスタントの検索と似ています。 詳しくは、[Adobe Workfront計画CX Enterprise Coworkerの概要](/help/quicksilver/planning/general/planning-cx-coworker-overview.md)を参照してください。


AI アシスタントは、Workfront Planningの次の領域で見つけることができます。

* 画面の右上隅にあるメインナビゲーションバー。
* レコードの詳細領域内で、プレビューでレコードを開いた後、またはレコードのページを開いた後。

### 計画領域のAI アシスタントにアクセスします

1. Workfrontにログインし、左上隅の&#x200B;**メインメニュー** アイコン ![行メインメニュー](assets/lines-main-menu.png)をクリックしてから、**計画**&#x200B;をクリックします。

   計画領域が開きます。

1. **ワークスペースカード**&#x200B;をクリックします。

1. （オプション） **レコードタイプカード**&#x200B;をクリックします。

1. （オプション） **レコード**&#x200B;をクリックして、レコードの&#x200B;**詳細** ページを開きます。

1. グローバルナビゲーションバーの画面の右上隅、またはレコードのプレビューまたはページの右上隅にある&#x200B;**AI アシスタントアイコン**&#x200B;をクリックします。

   ![AI アシスタント アイコン &#x200B;](assets/ai-assistant-icon-highlighted.png)

1. 提供されたスペースで、AI アシスタントのコマンドを入力し始め、完了したら「Enter」をクリックします。

   ![空のコマンドボックスを含むAI アシスタントパネル &#x200B;](assets/ai-assistant-panel-with-empty-command-box.png)

   例えば、次のいずれかを入力します。

   * 開始日が7月4日で終了日が7月30日のキャンペーンを作成します
   * 日付が決定されるサマーキャンペーンレコードの「説明」フィールドを更新します
   * 最後のレコードを削除
   * レコードの復元

   AI アシスタントがコマンドを処理する間、視覚的なインジケーターが表示され、応答時間に対する期待値が設定されます。

   応答が成功した後、提供されたリンクに従うか、左側の変更に注意してください。



