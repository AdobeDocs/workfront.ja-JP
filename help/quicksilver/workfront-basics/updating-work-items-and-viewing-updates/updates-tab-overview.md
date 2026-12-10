---
content-type: overview
product-area: projects
navigation-topic: update-work-items-and-view-updates
title: アップデートセクションの概要
description: オブジェクトの「更新」セクションには、オブジェクトに対してユーザーが行ったコメント、またはオブジェクトの変更をトラックするシステム更新が表示されます。
author: Alina
feature: Get Started with Workfront
exl-id: f8bf374f-703d-416a-9f36-28a6708620bc
TQID: 'https://experienceleague.adobe.com/NqVbeRxC-1ZOBHKNGLl8XRajN701qE2G5elE-fxDCkI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1494'
ht-degree: 54%
---
# 「更新」セクションの概要

<!-- Audited: 1/2024 -->

<span class="preview">このページでハイライト表示されている情報は、まだ一般に利用できない機能を示します。 すべてのユーザーのプレビュー環境でのみ使用できます。 リリースからプレビューの後、高速リリースを有効にしたお客様は、同じ機能を毎月実稼動環境でも使用できます。</span>

<span class="preview">迅速リリースについて詳しくは、[組織での迅速リリースを有効または無効にする](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。</span>

オブジェクトの「更新」セクションには、オブジェクトに対してユーザーが行ったコメント、またはオブジェクトの変更をトラックするシステム更新が表示されます。

<!--
>[!IMPORTANT]
>
>We are currently redesigning the commenting experience in Adobe Workfront.
>
>Depending on what objects you access the commenting experience for, you might see the following functionality for the Updates section:
>* The new experience
>* The legacy experience
>* The new and the legacy experience
>
>For more information about the new commenting experience and its availability, see [New commenting experience](../../product-announcements/betas/new-commenting-experience-beta/unified-commenting-experience.md). 
>
><Span class="preview"> The legacy commenting experience has been removed from projects, tasks, issues, and documents in the Preview environment. </span>
>
>The new commenting experience is available only for the Updates section of Workfront objects, and it is not available when you access updates from the following areas:
>
> * Home
> * Summary panel in lists
> * Summary panel in timesheets 
> * Summary panel in the Workload Balancer
>
><span class="preview">The new commenting experience is available in the Summary panel in lists, timesheets, and the Workload Balancer in the Preview environment and in the Production environment for customers who have opted for the fast release process.
-->

## 「更新」セクションの概要

オブジェクトの「更新」セクションには、システムの更新と、ユーザーが過去 90 日以内に行った最新の更新のうち最大 200 件が表示されます。

![「更新」セクション](assets/updates-tab-with-unified-experience-for-issues-all-tab.png)

<!--Info for April 11: Add the following right under the screen shot above:-->

次のオブジェクトには、コメントを追加したりシステムの更新を確認したりできる「更新」セクションがあります。

* プロジェクト
* タスク
* イシュー
* プログラム
* ポートフォリオ
* テンプレート
* テンプレートタスク
* ユーザー
* タイムシート
* チーム
* Goals
* イテレーション

次のオブジェクトには、コメントを追加したり、システムの更新を確認したりできる領域があります。

* ボード上のカード
* Workfront計画のレコード

<!--info for April 11: remove all the information below, all the way down to the following section: -->

<!--
Depending on what objects you access the commenting experience for, you might find the following experience for the Updates section:

* Both the new and legacy commenting experience for the following objects: 

  * Project
  * Task (this includes Stories)
  * Issue
  * Document

    >[!TIP]
    >
    >Use the New commenting option to display the new commenting experience (when you enable it) or the legacy commenting experience (when you disable it). The new commenting experience is the default. For more information, see [New commenting experience](../../product-announcements/betas/new-commenting-experience-beta/unified-commenting-experience.md). 

* Only the new commenting experience for the objects listed below. There is no option to enable the legacy commenting experience for these objects:   

  * Goal

    >[!NOTE]
    >
    >You must have an additional license to Adobe Workfront Goals to be able to access this area of Workfront. For more information, see [Requirements to use Workfront Goals](../../workfront-goals/goal-management/access-needed-for-wf-goals.md). 

  * Card on a board
  * Team
  * Template
  * Template Task
  * Timesheet
  * Program
  * Portfolio
  * User

* Only the legacy commenting experience for the following objects:

  * Iterations

    There is no option to enable the new commenting experience for iterations. For more information, see [Manage iteration comments](/help/quicksilver/agile/use-scrum-in-an-agile-team/iterations/manage-iteration-updates.md). 
-->

<!--Info for April 11: reword the section title below to: Overview of the Updates section; and remove the preview tags-->

### セクションタブの概要を更新

![「更新」セクション](assets/updates-tab-after-unified-experience-for-tasks-all-tab.png)

「更新」セクションには、次のタブに情報が表示されます。

* **コメント**：ユーザーが行ったコメントと、そのコメントに対する返信を表示します。 「コメント」タブを使用して、新しいコメントを追加したり、既存のコメントに返信したりします。

  <div class="preview">

  * **ピン留めされたスレッド**：ピン留めされた最上位のコメントは、「コメント」タブの「ピン留めされたスレッド」セクションに表示されます。

    スレッドは、「更新」セクションがあるオブジェクトの「コメント」タブでのみ固定できます。 Workfrontの他の領域（掲示板やホームなど）では、スレッドをピン留めすることはできません。

  </div>

  オブジェクトの更新について詳しくは、[作業の更新](../updating-work-items-and-viewing-updates/update-work.md)を参照してください。

  <span class="preview">解決されたコメントを非表示または表示するフィルターが、**コメント** タブに含まれています。 詳しくは、[作業の更新](/help/quicksilver/workfront-basics/updating-work-items-and-viewing-updates/update-work.md)を参照してください。</span>

* **システム アクティビティ**: Workfrontがオブジェクトに特定のイベントを記録するために作成する情報メッセージであるシステム更新を表示します。 例えば、ステータス、名前またはカスタムフィールドの変更は、システム更新で取り込むことができます。 Workfront またはグループ管理者は、オブジェクトのシステム更新を有効にすることができます。 従来のコメントエクスペリエンスでシステムアクティビティレコードに対して行われた応答は、読み取り専用として「システムアクティビティ」タブに入力されます。 詳しくは、[システム更新の設定](../../administration-and-setup/set-up-workfront/system-tracked-update-feeds/configure-system-updates.md)を参照してください。
* **すべて (読み取り専用)**：ユーザーコメントとシステムアクティビティコメントの両方を 1 か所に表示します。 これは表示専用のタブです。 「すべて」タブでは、コメントに返信したり、既存のコメントに他のユーザーをタグ付けしたりすることはできません。 特定のコメントに返信するには、「すべて」タブから「コメント」タブへのリンクを使用します。 オブジェクトの更新について詳しくは、[作業の更新](../updating-work-items-and-viewing-updates/update-work.md)を参照してください。

  >[!NOTE]
  >
  >「コメント」タブと「システム」アクティビティのタブは、リアルタイムで更新されます。 最新の更新を表示するには、「すべて」タブを更新する必要があります。
* **コメントの要約**：右側のAI アシスタントまたは同僚パネルが開き、AIが生成したオブジェクトのすべての更新履歴の概要が表示されます。

  >[!NOTE]
  >
  >「**コメントの要約**」タブを使用するには、署名済みのAI アシスタント契約書を持っているか、設定エリアで同僚とMCPの環境設定を有効にする必要があります。 企業には、AI アシスタントやCX Enterprise Coworker for Workfrontがあります。
  >
  >2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。 AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。
  >
  >詳しくは、[WorkfrontのAI アシスタント &#x200B;](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)および[WorkfrontのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-in-workfront.md)を参照してください。


### 異なるオブジェクトの更新領域の類似点と相違点

異なるオブジェクトに対するコメントとアップデートの表示方法には違いがあります。

* 次のオブジェクトは、「更新」セクションの3つのタブすべてで同様のエクスペリエンスを持っています。

  * プロジェクト
  * タスク
  * イシュー
  * プログラム
  * ポートフォリオ
  * ユーザー
  * タイムシート

* 次のオブジェクトには、「システム活動」タブまたは「すべて」タブがなく、「コメント」タブのエクスペリエンスは他のすべてのオブジェクトと一致します。

  * チーム
  * テンプレート
  * テンプレートタスク

* 次のオブジェクトには、「システム活動」タブまたは「すべて」タブがありません。「コメント」タブのエクスペリエンスは、他のすべてのオブジェクトとは異なります。

  * イテレーション
  * ボード領域のアドホックカード

    カードの更新について詳しくは、[ボードへのアドホックカードの追加](/help/quicksilver/agile/get-started-with-boards/add-card-to-board.md)を参照してください。

* 次のオブジェクトには「システム活動」タブがあり、「すべて」タブはありません。

  * ボード領域の接続されたカード

    詳しくは、[&#x200B; ボードで接続されたカードを使用](/help/quicksilver/agile/get-started-with-boards/connected-cards.md)を参照してください。

* 次のオブジェクトには、「システム活動」タブに代わる「履歴」タブがあります。

  * Workfront計画のレコード

    詳しくは、[履歴セクションの概要](/help/quicksilver/planning/records/history-section-overview.md)を参照してください。

* 次のオブジェクトには「すべて」タブがなく、「コメント」タブのエクスペリエンスは、ほとんどのオブジェクトと一致します。

  * Goals

    目標の更新について詳しくは、[目標のコメントの管理](/help/quicksilver/workfront-goals/goal-management/manage-goal-comments.md)を参照してください。

<!-- info for April 11: hide the entire section below: -->

<!--
### Overview of the legacy Updates section 

![Updates tab](assets/updates-tab-before-unified-experience-for-tasks.png)

The legacy Updates section shows the following information:

* **User updates**: Comments made by users and replies to those comments. 
* **System updates**: Informational messages that Workfront creates to record certain events on an objects. For example, you can capture changes in status, name, or custom fields with system updates. Your Workfront or group administrator can enable system updates for your objects. For more information, see [Configure system updates](../../administration-and-setup/set-up-workfront/system-tracked-update-feeds/configure-system-updates.md).

The following objects don't record system updates:

* Team
* Template
* Template Task
* Iterations
-->

## 上位ランキングのオブジェクトにも表示される更新

特定のオブジェクトに対するコメント、返信まはたシステム更新は、上位ランキングオブジェクトの「更新」セクションにも表示されます。

例えば、タスクを更新すると、その更新はタスクの「更新」セクションと、そのタスクを含んだプロジェクトの「更新」セクションに表示されます。

コメントが上位ランキングのオブジェクトにも表示されるオブジェクトを次の表に示します。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <thead> 
  <tr> 
   <th><strong>元の更新が追加されたオブジェクト</strong> </th> 
   <th> <p><strong>元の更新も表示される上位ランキングのオブジェクト</strong> </p> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td>イシュー</td> 
   <td>プロジェクト</td> 
  </tr> 
  <tr> 
   <td>タスク</td> 
   <td>プロジェクト</td> 
  </tr> 
  <tr> 
   <td>プロジェクト</td> 
   <td>プログラム、ポートフォリオ</td> 
  </tr> 
  <tr data-mc-conditions=""> 
   <td>ドキュメント </td> 
   <td>ドキュメントが添付されるオブジェクト、プロジェクト </td> 
  </tr> 
 </tr> 
  <tr data-mc-conditions=""> 
   <td>プルーフ </td> 
   <td>ドキュメント </td> 
  </tr>

<tr> 
   <td>プログラム</td> 
   <td>ポートフォリオ</td> 
  </tr> 
  <tr> 
   <td>ユーザー</td> 
   <td>チーム</td> 
  </tr> 
  <tr> 
   <td>タイムシート</td> 
   <td><p>ユーザー、チーム</p>
   <p><b>メモ</b></p>
   <p>タイムシートのコメントは、コメントを作成したユーザーの「更新」セクションおよびホームチームの「更新」セクションに表示されます。</p>
   </td> 
  </tr> 
  <tr> 
   <td>テンプレートタスク</td> 
   <td>テンプレート</td> 
  </tr> 
  <tr> 
   <td>ストーリー</td> 
   <td>イテレーション、チーム</td> 
  </tr> 
  <tr> 
   <td>イテレーション</td> 
   <td>チーム</td> 
  </tr>

<tr> 
   <td>結果</td> 
   <td>目標</td> 
  </tr> 
  <tr> 
   <td>アクティビティ</td> 
   <td>目標</td> 
  </tr> 
 </tbody> 
</table>

<!--info for April 11: hide the note below-->

<!--
>[!NOTE]
>
>Replies added to system updates do not roll up to the parent object. Only direct replies on a child object and replies added to existing updates roll up to parent objects.
>
>For information about the object hierarchy in Adobe Workfront, see [Understand objects in Adobe Workfront](../../workfront-basics/navigate-workfront/workfront-navigation/understand-objects.md).
>
> It is not possible to reply to system updates in the new commenting experience. For more information, see [New commenting experience](../../product-announcements/betas/new-commenting-experience-beta/unified-commenting-experience.md).
-->


## 「更新」セクションの概要

チームの「更新」セクションでは、他のユーザーに代わって更新を入力する場合の制限事項がいくつかあります。

### ユーザーとチームにとっての考慮事項

ユーザーとチームの更新を表示する際は、次の点を考慮してください。

* チームの「更新」セクションで新しいコメントを追加できません。

* チームで表示する更新に返信を追加できます。 返信は、チームの「更新」セクションとそのチームが属するオブジェクトの「更新」セクションにも表示されます。

* ユーザーおよびチームの「更新」セクションでは、過去 90 日間に入力された更新を表示できます。

  ユーザーまたはチームに対して行われたすべての更新を 90 日の制限を超えて確認する場合は、メモに関するレポートを作成できます。 ユーザーまたはチームが行った更新をすべて表示する時間フィルターをレポートに含めないでください。 詳しくは、[カスタムレポートの作成](../../reports-and-dashboards/reports/creating-and-managing-reports/create-custom-report.md)を参照してください。

* チームの「更新」セクションには、次のオブジェクトに追加されたコメントが入力されます。

  * ユーザー
  * ストーリー
  * タイムシート
  * イテレーション

* チームの「更新」セクションには、チームのメンバー全員が行った更新が表示され、そのチームが関連付けられていないプロジェクトの更新も含まれます。 更新は、チームが関連付けられているプロジェクトやその他のオブジェクトによってフィルタリングされません。 特定のプロジェクトの更新を表示するには、そのプロジェクトの「更新」セクションに移動します。

* ユーザーの「更新」エリアの「システム更新」タブには、他のオブジェクトの更新が表示されます。 次の更新は、ユーザーのプロファイルの「システム更新」タブに表示される更新です。これらのフィールドが設定の「更新フィード」領域で追跡されている場合に表示されます。

  * ドキュメントの追加、削除、その他のドキュメントの更新
  * 時間の追加、削除、代理での追加、およびその他の時間エントリの更新
  * カスタムフィールドの更新
  * ユーザープロファイルの更新（ユーザーのアバター、携帯電話番号、フィールドについて私に話す、タイトルの更新）
  * ユーザーの追加、削除、アクセスレベルの変更、組み込みユーザーフィールドの変更
  * タスクやプロジェクトからの財務情報。

### 別のユーザーの代わりにコメントを入力する際の制限

Adobe Workfront 管理者とグループ管理者は、他のユーザーとしてログインし、Workfront でコメントの入力などのアクションを実行できます。

詳しくは、[別のユーザーとしてログイン](../../administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md)を参照してください。

別のユーザーとしてログインし、コメントを追加する際は、次の点を考慮してください。

* 別のユーザーに代わって行われたコメントは、コメントに示されます。

* グループ管理者は、別のユーザーの代わりにコメントを作成できますが、そのコメントは削除できません。 別のユーザーに代わって作成したコメントを削除できるのは、Adobe Workfront 管理者のみです。

* Workfront 管理者またはグループ管理者は、ユーザーとしてログアウトし、自分自身として再度ログインした場合にのみ、別のユーザーに代わって追加したコメントを編集できます。 別のユーザーに代わってコメントを削除できません。

## ジャーナルエントリレポートを使用した作業アイテムのシステム更新の表示

ジャーナルエントリレポートには、プロジェクト、タスク、イシューの更新エリアからシステムの更新が表示されます。

このレポートでは、次の情報を確認できます。

* ステータスの変更が発生した回数
* タスクまたはイシューがいつ削除されたか
* 重要なカスタムフィールドの値が、プロジェクトの過程でどのように変化したか
* プロジェクトの過程で変わった重要な日付
* プロジェクトの過程で優先度が変更されたかどうか
* プロジェクトの所有者が変更されたかどうか

詳しくは、「[&#x200B; ジャーナルエントリレポートを使用した更新領域に関するレポート &#x200B;](../../reports-and-dashboards/reports/creating-and-managing-reports/create-journal-entry-report.md)」を参照してください。
