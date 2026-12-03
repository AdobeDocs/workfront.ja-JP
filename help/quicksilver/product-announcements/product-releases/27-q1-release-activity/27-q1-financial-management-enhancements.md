---
title: 2027年第1四半期の財務管理の強化
description: 2027年第1四半期の財務管理の強化
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 5%
---

# 2027年第1四半期の財務管理の強化

このページでは、プレビュー環境への2027年第1四半期リリースで行われたFinancial Managementの機能強化について説明します。 これらの機能強化は、前述のように本番環境で利用できるようになります。

2027年第1四半期リリースサイクルのこの時点で利用可能なすべての変更のリストについては、[2027年第1四半期リリースの概要](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)を参照してください。

## ユーザーに対する有効な担当業務の日付

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日

ユーザーに異なる期間の異なる担当業務を割り当てることができるようになりました。 ユーザーのプロファイルを編集する際に、**日付ごとに役割を定義**&#x200B;をクリックし、プライマリの役割とその他の役割を選択し、各役割の割り当て率を入力し、役割がアクティブになる日付を選択します。 開始日を将来に設定し、ユーザーの以前の役割を表示し、日付定義を削除できます。

Workfrontでは、財務情報を計算する際に、作業日にアクティブな担当業務が使用されます。 例えば、ユーザーがジュニアDesignerの期間中に記録した時間は、シニアDesignerに昇格した後でも、ジュニアDesignerの料金で課金されます。 日付効果的な担当業務は、実際のコストと収益、計画されたコストと収益、人員配置プラン、およびリソースプランナーの時間当たりのコストで使用されます。

ユーザーのプロファイルに直接設定されたコスト率または請求レートは、引き続き担当者率よりも優先されます。

詳しくは、[&#x200B; ユーザーのプロファイルの編集](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)および[収益とコスト階層の概要](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md)を参照してください。

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## 為替レートを無効にする

>[!NOTE]
>
>プレビュー：2026年12月3日（PT）
>プロダクション高速リリース：2026年12月17日（PT）
>すべての人のための制作：2027年1月21日

システム管理者は、為替レートのリストから通貨を非アクティブ化できるようになりました。

通貨を削除する代わりに通貨を非アクティブ化すると、後で通貨を再びアクティブ化できます。

非アクティブ化された通貨は、リストオプションとして表示されません。 例えば、非アクティブ化された通貨をプロジェクトのデフォルト通貨として設定することはできません。 非アクティブ化前にその通貨と為替レートでプロジェクトが設定されている場合、その通貨はプロジェクトに残ります。

詳細については、[為替レートの設定](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)を参照してください。
