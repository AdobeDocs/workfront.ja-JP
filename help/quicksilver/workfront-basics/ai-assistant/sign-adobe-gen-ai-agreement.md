---
title: Adobe 生成 AI 契約への署名
description: Workfront管理者がAdobe Gen AI契約書をリクエストする方法について説明します。この契約書は、AI機能を有効にする前に署名する必要があります。
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 69%
---
# Adobe 生成 AI 契約への署名

<!--
becky check me: This article was created by moving the "Sign the Adobe Gen AI agreement" section out of "AI Assistant in Workfront" (ai-assistant-overview.md). Please check:
1. The steps still describe requesting the agreement from the AI Assistant panel. AI Assistant is transitioning to CX Enterprise Coworker. Confirm whether there is a different way to request the agreement, and whether AI features other than AI Assistant (AI Reviewer, brands, Project Health, auto-fill, AI Collaborators) use the same process.
2. The access requirements table was copied from the AI Assistant overview. Confirm that the package and license are correct for requesting the agreement, and what access level the administrator needs.
3. The article location (ai-assistant folder) and the TOC placement.
-->

Adobeでは、Adobe WorkfrontのAI機能を有効にする前に、署名済みのAdobe Gen AI契約書がファイルに登録されている必要があります。 例えば、AI アシスタント、AI レビュアー、その他のAIを活用した機能を使用するには、契約書が必要です。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>Select以上 </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td><p>標準</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td><p>Workfront 管理者である必要があります。</p></td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 契約書が署名されていない場合のユーザーの表示

組織が Adobe 生成 AI 契約に署名していない場合、組織に対して AI アシスタントを有効にすることはできません。

Adobe 生成 AI 契約が署名されていない場合、ユーザーが AI アシスタントを使用しようとすると、次のメッセージが表示されます。

* ユーザー：ユーザーは、AI アシスタントが組織で有効になっていないこと、および Workfront 管理者に連絡し、AI アシスタントをリクエストできることが通知されます。
* 管理者：Adobe 生成 AI 契約に署名していないこと、および署名する契約書のコピーを送信するようリクエストできることが通知されます。

## Adobe Gen AI契約のリクエスト

1. Workfront 管理者は、AI アシスタントアイコン ![AI アシスタントアイコン](/help/quicksilver/workfront-basics/ai-assistant/assets/ai-assistant-icon.png) をクリックします。
1. AI アシスタントパネルで入力を開始します。
1. Adobe 生成 AI 契約メッセージが表示されたら、「**契約をレビュー**」をクリックします。
1. Adobe 生成 AI 契約に署名する組織の担当者の名前とメールアドレスを入力します。

   署名する契約書が担当者に送信されます。 署名済み契約書を返送後、アドビが内容を確認すると、組織に対して AI アシスタントが有効になります。

   >[!NOTE]
   >
   >* 署名済み契約書を返送後、アドビが内容を確認し、AI アシスタントを有効にするまで 1～3 営業日かかります。
   >* 有効にした後、組織のインスタンスで利用可能なAI アシスタントのオプションが表示されない場合は、Workfront カスタマーサポートにお問い合わせください。
