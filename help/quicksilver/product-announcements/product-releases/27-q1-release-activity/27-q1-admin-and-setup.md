---
title: 2027年第1四半期：管理者の機能強化
description: 2027年第1四半期：管理者の機能強化
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 3%
---

# 2027年第1四半期：管理者の機能強化

このページでは、2027年第1四半期リリースのプレビュー環境に対する管理者の機能強化について説明します。 これらの機能強化は、前述のように本番環境で利用できるようになります。

2027年第1四半期リリースサイクルのこの時点で利用可能なすべての変更のリストについては、[2027年第1四半期リリースの概要](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)を参照してください。

## 一括編集で高度な表示ロジックを適用するための新しいシステム環境設定

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日
>[!BADGE Workflow Prime以降]{type=Informative}

システム環境設定の新しい設定を使用して、オブジェクトを一括編集する際に高度な表示ロジックが機能するかどうかを設定できるようになりました。

**一括編集で高度な表示ロジックを有効にする**&#x200B;を選択すると、オブジェクトの一括編集中に高度な表示ロジックが評価され、適用されます。 設定されたルールと条件にもとづいて、フィールドの表示と動作を動的に制御します。

このオプションを選択しない場合、一括選択したオブジェクトのフィールドにロジックは適用されません。

現時点では、このオプションは高度な表示ロジックに対してのみ有効で、他のロジックタイプには適用されません。

詳細については、[&#x200B; システム環境設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)および[&#x200B; カスタムフォームとフィールドへのロジックルールの追加](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)を参照してください。

## 基本表示ロジックを高度な表示ロジックに変換

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日
>[!BADGE Workflow Prime以降]{type=Informative}

カスタムフォームのフィールドに基本的な表示ロジックを適用し、「詳細ロジック」オプションをオンにすると、既存の基本的なロジックが自動的に高度な表示ロジック式に変換されます。 ロジックを再作成する必要はありません。

詳細については、[&#x200B; カスタムフォームとフィールドへのロジックルールの追加](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)を参照してください。

## レイアウトテンプレートでカスタムアプリケーションをピン留めしたページとして追加する

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日

現在、システムユーザーはWorkfrontのカスタムアプリケーションにアクセスし、個人用のピン留めページとして設定できます。 この機能強化により、管理者はカスタムアプリケーションをレイアウトテンプレートのピン留めページとして追加できます。

カスタムアプリケーションは、レイアウトテンプレートで固定ページオプションとして使用できるようになる前に、個別に作成する必要があります。

詳しくは、[&#x200B; レイアウトテンプレートを使用したピン留めページのカスタマイズ &#x200B;](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)および[Adobe App Builderを使用したWorkfrontのカスタムアプリケーションの作成](/help/quicksilver/app-builder/app-builder.md)を参照してください。

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## カスタム四半期の変更

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日

設定のカスタム四半期エリアの名前が、日付とイベントに変更されました。

自社で購入したパッケージによっては、システム管理者として次のような問題が発生する場合があります。

* Workfront パッケージを使用しているお客様の場合、設定のカスタム四半期エリアの名前が日付とイベントに変更されました。 この領域の機能は、これらの顧客に対しては変更されていません。
* Workfrontとプランニングパッケージを使用しているお客様の場合、カスタム四半期エリアの名前を日付とイベントに変更することに加えて、次の3つのセクションも新しいエリアに追加されました。
  * カスタム四半期
  * 地域の祝日
  * カスタムイベント

休日またはカスタムイベントを含む追加の領域で、カスタムカレンダーを設定できるようになりました。 Workfront Planningのタイムラインビューとカレンダービューには、祝日とカスタムイベントが表示されます。 Workfrontからは見えません。

詳しくは、[&#x200B; カスタム四半期、日付、イベントの設定](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)を参照してください。

## 数式の定数

>[!NOTE]
>
>プレビュー：2026年12月2日（PT）
>プロダクションの迅速なリリース：未定
>すべての人のための制作：未定

管理者は、計算フィールドで参照できるグローバルに定義された再利用可能な式である数式定数を作成できるようになりました。 **設定** > **カスタム Forms** > **数式定数**&#x200B;で式を1回定義し、計算ロジックを複製することなく、複数のカスタムフォームの計算フィールドで{CONST:constantName}構文で参照します。 数式定数は、他の数式定数を参照することもできます。

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## タイムシート プロファイルと時間タイプ リストのインターフェイスの更新

>[!NOTE]
>
>プレビュー：2026年11月19日（PT）
>プロダクション高速リリース：2026年11月19日（PT）
>すべての人のための制作：2026年11月19日
>[!BADGE スケジュール外]{type=Neutral}

「設定」セクションのタイムシートプロファイルと時間タイプのリストのルックアンドフィールを更新し、強化リストに変換しました。

詳しくは、[拡張リストの使用](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md)を参照してください。

## Workfront計画で利用可能な環境プロモーション

>[!NOTE]
>
>実稼動およびサンドボックスの高速リリース：2026年11月12日（PT）
>Production, Preview, Sandbox for everyone: 2026年12月17日
>[!BADGE スケジュール外]{type=Neutral}

>[!NOTE]
>
>Workfront Planningの環境プロモーションは、ワークフローパッケージに加えてWorkfront Planning パッケージを購入したお客様のみが利用できます。 Workfront Planningをスタンドアロン製品として購入したお客様は使用できません。

Workfront管理者は、Workfront Planning ワークスペースとそのオブジェクトを環境から別の環境に昇格できるようになったため、手動で設定を再構築する必要がなくなりました。 これにより、時間を節約し、手作業による設定ミスを減らすことができます。

書き出されたワークスペースに属していないレコード、オートメーション、フィールドは昇格できません。

この機能を使用するには、PrimeまたはUltimate Workflow and Planning パッケージ、標準ライセンス、Workfront管理者アクセス権が必要です。

詳しくは、[Workfront Planningの環境プロモーションの使用](/help/quicksilver/planning/general/planning-environment-promotion.md)を参照してください。

## 添付されたカスタムフォームを削除するための権限

>[!NOTE]
>
>プレビュー：2026年10月29日（PT）
>プロダクション高速リリース：2026年11月12日（PT）
>すべての人のための制作：2027年1月21日

カスタムフォームを共有する際に、フォームへの管理アクセス権を持つユーザーに対して、フォームが添付されているオブジェクトからフォームを削除する権限を設定できるようになりました。

詳しくは、[カスタムフォームを共有](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)を参照してください。

## カスタムフィールドを特集フィールドとしてマーク

>[!NOTE]
>
>プレビュー：2026年10月29日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日

フィールドリストまたはカスタムフォームデザイナーで、カスタムフィールドをフィーチャーフィールドとしてマークできるようになりました。 特定のリストやレポート（プロジェクト、タスク、イシューリストなど）で作業し、フィルター、ビュー、グループ化を構築すると、これらのフィールドは、**おすすめフィールド** セクションの利用可能なフィールドのリストの上部に表示されます。

「おすすめ」とマークされたフィールドは、フォームデザイナーのフィールドライブラリの上部にも表示されます。

詳しくは、[&#x200B; カスタムフォームの作成](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)を参照してください。

## 形式を変更する際にカスタムフィールドで検証された値

>[!NOTE]
>
>プレビュー：2026年10月29日（PT）
>プロダクション高速リリース：2026年11月12日（PT）
>すべての人のための制作：2027年1月21日

既存のテキストカスタムフィールド形式を数値または通貨に変更すると、システムが互換性のない値をチェックするようになりました。

フィールドの既存の値がすべて数値の場合、フィールド形式が更新されます。 ただし、既存の値のいずれかが数値以外の場合は、フィールドを保存すると互換性のない値がクリアされるという警告メッセージが表示されます。

詳しくは、[&#x200B; カスタムフォームの作成](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)を参照してください。

## 変更履歴がCanvas ダッシュボードオブジェクトを追跡するようになりました

>[!NOTE]
>
>プレビュー：2026年10月29日（PT）
>プロダクション高速リリース：2026年10月29日（PT）
>すべての人のための制作：2026年10月29日
>[!BADGE スケジュール外]{type=Neutral}

変更履歴では、Canvas ダッシュボードへの変更が記録されるようになりました。 ダッシュボードやレポートを作成、更新、削除したユーザー、作成日時、変更内容を確認できます。

Canvas ダッシュボードの変更のトラッキングを開始するには、設定/トラッキングの変更/設定で&#x200B;**ダッシュボード**、**レポート**&#x200B;および&#x200B;**レポート設定** オブジェクトを設定する必要があります。

詳しくは、[変更履歴の表示と管理](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md)を参照してください。
