---
title: 監査ログ概要
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: Adobe Workfront 管理者は、監査ログを使用して、過去 90 日間にシステムでトリガーされたユーザーの変更を追跡できます。
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 79%
---
# 監査ログの概要

<!--Audited: 08/2025-->

Adobe Workfront 管理者は、以下に説明する監査ログを使用して、過去 90 日間にシステムでトリガーされたユーザーの変更を追跡できます。

これらの監査ログに表示する内容を表示およびフィルタリングする手順については、[監査ログの表示と書き出し](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md)を参照してください。

## 監査ログに記録される情報

次のフィールドは、すべての監査ログエントリに記録されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">日付および時刻</td> 
   <td>アクションが発生した日時。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ログタイプ</td> 
   <td>監査ログのタイプ（アクセスレベル、カスタムフォームなど）。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">ユーザー名</td> 
   <td> <p>アクションを実行したユーザーの名前。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクション</td> 
   <td> 変更、作成、削除など、ユーザーが実行したアクション。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">オブジェクト</td> 
   <td> アクションの結果として影響を受けるオブジェクトの名前。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">詳細</td> 
   <td>アクションに関するその他の詳細。 テキストの上にマウスを置くと、すべてのメッセージが表示されます。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">IP アドレス</td> 
   <td> <p>アクションを実行したユーザーの IP アドレス。</p> <p>一部のシステム操作では、IP アドレスを使用できません。</p> </td> 
  </tr> 
 </tbody> 
</table>

## 監査ログのタイプと、それらをトリガーするアクション

* [すべてのログタイプ](#all-log-types)
* [アクセスレベル](#access-level)
* [ビジネスプロファイル](#business-profiles)
* [ビジネスルール](#business-rules)
* [会社](#company)
* [状況](#condition)
* [カスタムフィールド](#custom-field)
* [カスタムフォーム](#custom-forms)
* [カスタムセクション](#custom-section)
* [為替レート](#exchange-rate)
* [グループ](#group)
* [担当業務](#job-role)
* [Portfolio コンバージョン &#x200B;](#portfolio-conversion)
* [プライマリフォルダー](#primary-folder)
* [優先度](#priority)
* [プロジェクト環境設定](#project-preference)
* [重大度](#severity)
* [ステータス](#status)
* [サンドボックスの更新](#sandbox-refresh)
* [タスクと問題の設定](#tasks-issues-preferences)
* [&#x200B; ユーザー](#user)
  <!--* [Login Attempt](#login-attempt)-->

### すべてのログタイプ

監査ログには、次の情報が記録されます。

* ログインの成功
* 明示的ログアウト
* Workfrontが処理したログイン失敗イベント（Adobe Admin Console オンボーディング後に認証サービスから受信したイベントを含む）。

適用範囲は、認証フローによって異なります。 これらのログは、失敗したAdobe IMSや外部ID プロバイダー認証の試みの完全な記録ではなく、すべてのセッションの有効期限や終了が必ずしも記録されるわけではありません。

エントリは、ブラウザーをモバイルアクティビティと区別するものではなく、必ずしも新しいインタラクティブログインを表すものではありません。

Workfront管理者が別名でログインを使用すると、結果として表示されるログイン監査エントリには、個々のユーザー名ではなく「ユーザー名」フィールドに「システム」と表示されます。 システムアトリビューションは、他のシステムコンテキストイベントにも使用され、それ自体では「別名でログイン」アクションを識別しません。

### アクセスレベル {#access-level}

ユーザーが次のいずれかのアクションを実行すると、アクセスレベルログエントリが生成されます。

* アクセスレベルの作成
* アクセスレベルの削除
* アクセスレベルの変更

  * ライセンスタイプの変更
  * プロジェクト、タスク、イシュー、ポートフォリオ、プログラム、レポート、ドキュメント、ユーザー、またはテンプレートに対する権限の変更

    >[!NOTE]
    >
    >財務データに対する権限の変更、または表示と編集のアクセスタイプ内での権限の変更は記録されません。
    >
    >例えば、ユーザーが計画担当者のアクセスタイプを表示から編集に変更した場合、「設定の微調整」ドロップダウンメニューに含まれる情報は表示されません。

### ビジネスプロファイル

ユーザーが次のいずれかの操作を行うと、システムはビジネスプロファイル監査ログエントリを生成します。

* ビジネスプロファイルを作成します
* ビジネスプロファイルを編集します。
* ビジネスプロファイルを削除します

### ビジネスルール

ビジネスルールは、Ultimate Workfront パッケージを購入したお客様のみが使用できます。 詳しくは、[&#x200B; ビジネスルールの作成と編集](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md)を参照してください。

ユーザーが次のいずれかの操作を行うと、システムはビジネスルール監査ログエントリを生成します。

* ビジネスルールを作成します
* ビジネスルールを編集します。

  * 名前の変更
  * エクスプレッションを追加または削除
  * トリガーの変更

* ビジネスルールを削除します

### 会社 {#company}

ユーザーが次のいずれかの操作を行うと、会社の監査ログエントリが生成されます。

* 会社の作成
* 会社の変更

  * 名前の変更
  * メンバーの追加または削除
  * [グループ] フィールドの値の追加、編集、または削除
  * 担当業務に対する会社請求率の追加または編集
  * 担当業務に対する会社請求率の削除
  * 組織のプライマリ会社として設定
  * カスタムフォームの添付または削除

* 会社の削除

ステータスの詳細については、[ステータスの概要](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)を参照してください。

### 状況 {#condition}

ユーザーが次のいずれかのアクションを実行すると、条件監査ログエントリが生成されます。

* 条件の作成
* 条件の変更

  * 名前の変更
  * カラーの変更
  * デフォルトとして設定
  * 条件の説明の変更または削除
  * 条件の表示または非表示

* 条件の削除

担当業務の設定について詳しくは、[カスタム条件の作成または編集](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md)を参照してください。

### カスタムフィールド {#custom-field}

カスタムフィールドの監査ログのエントリは、ユーザーが次のいずれかのアクションを実行すると生成されます。

* カスタムフィールドの作成
* カスタムフィールドの変更

  * APIの名前、ラベル、手順、形式を変更します
  * 表示タイプの変更

    これは、1 つの行、段落、ドロップダウン、チェックボックス、ラジオボタンのいずれかのタイプのフィールドの場合にのみ使用できます

  * フィールドサイズの変更

    これは、フィールドが次のいずれかのタイプである場合にのみ使用できます。単一行、段落、リッチテキスト

  * フィールド選択の追加、削除、または非表示
  * フィールド選択のラベルまたは値の編集
  * 選択する、またはデフォルトで選択しないフィールド選択の設定
  * 複数選択または単一の選択を許可するドロップダウンフィールドの設定
  * 時刻を表示する、または表示しない日付フィールドの設定
  * ハイパーリンクの編集、または説明テキストフィールドの値の変更

* カスタムフィールドの削除
* カスタムフィールドの共有

### カスタムフォーム {#custom-form}

ユーザーが次のいずれかのアクションを実行すると、カスタムフォーム監査ログエントリが生成されます。

* カスタムフォームの作成
* カスタムフォームの変更

  * 名前または説明の変更
  * [アクティブ] の有効化または無効化
  * フィールドまたはセクションの追加または削除
  * カスタムセクションでの [追加設定] の設定の変更
  * フィールドの必須または不要への変更
  * カスタムフィールドの計算の変更
  * 「説明のカーソルを合わせたテキスト」の計算フィールドに関連付けられた数式を表示または非表示にする
  * 以前の計算の更新を有効または無効にする
  * フィールドロジックを追加または変更します

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* カスタムフォームの削除
* カスタムフォームの共有

### カスタムセクション {#custom-section}

ユーザーがカスタムフォームで次のいずれかの操作を実行すると、カスタムセクション監査ログエントリが生成されます。

* カスタムセクションの作成
* カスタムセクションの名前または説明を変更
* カスタムセクションの削除

カスタムフォームのカスタムセクションについて詳しくは、[&#x200B; カスタムフォームの作成](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)を参照してください。

### 為替レート {#exchange-rate}

ユーザーが次のいずれかの操作を行うと、システムは為替レート監査ログエントリを生成します。

* 為替レートの作成
* 為替レートを変更します。

  * 通貨の追加
  * 通貨のレートの変更
  * システム全体のすべてのプロジェクトとレポートで、通貨をベース（デフォルト）通貨として設定

* 為替レートの削除

為替レートの設定について詳しくは、[為替レートの設定](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)を参照してください。

### グループ {#group}

ユーザーが次のいずれかの操作を実行すると、システムはグループ監査ログエントリを生成します。

* グループの作成
* グループの削除
* グループを変更します。

  * ユーザーの追加または削除
  * サブグループの追加または削除

### 担当業務 {#job-role}

ユーザーが次のいずれかの操作を行うと、担当業務監査ログエントリが生成されます。

* 担当業務の作成
* 担当業務の変更：

  * 名前の変更
  * 説明の追加、変更または削除
  * 時間あたりのコスト（コスト/時間）を追加、変更、または削除します。
  * 請求レート（請求/人）を追加、変更、または削除します。

* 担当業務の削除

担当業務の設定について詳しくは、[担当業務の作成と管理](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)を参照してください。

### ポートフォリオ変換

ポートフォリオがエンタープライズストレージを使用するように変換されたときの記録。

詳しくは、[Adobe クラウドストレージの概要](/help/quicksilver/review-and-approve-work/esm-overview.md)を参照してください。

### プライマリフォルダー

Adobe クラウドストレージドキュメントを格納するタスク、イシューのプロジェクトに関連付けられているメインドキュメントフォルダーに対する変更の作成、名前変更、移動、削除、および共有を記録します。


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### 優先度 {#priority}

ユーザーが次のいずれかの操作を行うと、優先度で監査ログエントリが生成されます。

* 優先度を作成
* 優先度を変更します。

  * 名前の変更
  * カラーの変更
  * デフォルトとして設定
  * 優先度の説明の追加、変更または削除
  * 優先度の表示または非表示

* 優先度の削除

優先度の設定について詳しくは、[優先度の作成とカスタマイズ](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md)を参照してください。

### プロジェクト環境設定 {#project-preference}

ユーザーが次のいずれかのアクションを実行すると、プロジェクト環境設定監査ログエントリが生成されます。

* カスタム四半期の作成
* プロジェクト環境設定の変更：

  * ロックまたはロック解除
  * 設定の 1 つを変更
  * 有効化、無効化または編集
  * タイムライン計算の編集

* カスタム四半期の削除

プロジェクト環境設定について詳しくは、[システム全体のプロジェクト環境設定の指定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。

### 重大度 {#severity}

ユーザーが次のいずれかのアクションを実行すると、重大度監査ログエントリが生成されます。

* イシューの重大度の作成
* イシューの重大度の変更：

  * 名前の変更
  * カラーの変更
  * デフォルトとして設定
  * 重大度の説明の変更または削除
  * 重大度の表示または非表示

* イシューの重大度の削除

担当業務の設定について詳しくは、[イシューの重要度を作成またはカスタマイズ](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md)を参照してください。

### サンドボックスの更新

サンドボックス更新のスケジュールとキャンセルを記録します。 更新の完了は記録されません。

### ステータス {#status}

ユーザーが次のいずれかのアクションを実行すると、ステータス監査ログエントリが生成されます。

* システムレベルまたはグループレベルでステータスを作成
* システムレベルまたはグループレベルでステータスを変更：

  * 名前の変更
  * デフォルトのステータスとして設定
  * ロックまたはロック解除
  * 表示または非表示
  * 色または説明の変更

* システムレベルまたはグループレベルでステータスを削除

ステータスについて詳しくは、[ステータスの概要](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)を参照してください。

### タスクと問題の設定 {#tasks-issues-preferences}

ユーザーが次のいずれかの方法でタスクとイシューの設定を変更すると、タスクとイシューの環境設定監査ログエントリが生成されます。

* 環境設定のロックまたはロック解除
* 環境設定の変更
* タスク、イシューまたはリクエストのアクセス設定の変更

タスクとイシューの環境設定について詳しくは、[システム全体のタスクとイシューの環境設定を指定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)を参照してください。

### ユーザー {#user}

ユーザーが次のいずれかのアクションを実行すると、ユーザー監査ログエントリが生成されます。

* ユーザーの作成

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >すべての組織がAdobe Admin Consoleにオンボーディングされているため、この機能は使用できなくなりました。詳細情報が必要な場合は、ネットワークまたは IT 管理者にお問い合わせください。

* ユーザーの削除
* ユーザーのアクセスレベル、会社、チーム、またはグループの変更
* ユーザーのアクティベート
* ユーザーのディアクティベート
