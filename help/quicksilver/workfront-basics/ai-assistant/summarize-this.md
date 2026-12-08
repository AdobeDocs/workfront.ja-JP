---
title: AI アシスタントを使用した要約
content-type: reference
description: 「この要約」機能を使用して、作業項目とドキュメントをすばやく要約できます。
author: Becky
feature: Get Started with Workfront
exl-id: b7d4d9a5-cdc5-43a6-a58f-57480f702034
TQID: 'https://experienceleague.adobe.com/rE6-LoIb9rlLjYMvVWOwpCDAsdYI-YcrrYXq4hcEUP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '439'
ht-degree: 11%
---
# AI アシスタントを使用した要約

>[!IMPORTANT]
>
>2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。 AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。 共同作業者について詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)を参照してください。

WorkfrontのAI アシスタントは、いくつかのオブジェクトを要約し、オブジェクトの意図や詳細を大まかに把握できます。

たとえば、AI アシスタントにプロジェクトを要約してもらう場合、プロジェクトの目的と状況に関する簡単な説明を返し、完了したタスクや保留中のタスクの例、追加の詳細やメモを提供します。

AI アシスタントは、次のオブジェクトを要約できます。

* プロジェクト
* タスク
* イシュー
* ドキュメント

>[!NOTE]
>
>AI アシスタントの要約の機能は、概要パネルとは異なります。
>
>Workfrontの概要パネルについて詳しくは、[概要](/help/quicksilver/workfront-basics/the-new-workfront-experience/summary-overview.md)を参照してください。



## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>任意 </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td><p>標準</p>
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

* Workfrontの管理者が、組織のAI アシスタントを有効にしている必要があります。

  詳しくは、「AI アシスタントの概要」の「[AI アシスタントの前提条件](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)」を参照してください。
* Workfront管理者が、アクセスレベルに対してAI アシスタントを有効にしている必要があります。

  詳しくは、[AI アシスタントの有効化または無効化](/help/quicksilver/workfront-basics/ai-assistant/enable-or-disable-assistant.md)を参照してください。

## 「要約」ボタンを使用した要約

次の領域には、AI アシスタントを使用して要約を生成するボタンがあります。

* プロジェクトヘッダー：プロジェクトの概要
* 更新領域：コメントの要約

「プロジェクトを要約」ボタンまたは「コメントを要約」ボタンを使用するには：

1. ボタンをクリックします。

   AI アシスタントが開き、更新ストリームに対するプロジェクトまたは過去7日間のコメントの要約を求めるプロンプトが表示されます。

   AI アシスタントは、オブジェクトの大きさや複雑さによっては、概要を生成するのに少し時間がかかることがあります。

1. AI アシスタントパネルでAIの概要を表示します。
1. （オプション）必要な情報が表示されるように、プロンプトを調整します。

   例えば、「コンテンツを要約」プロンプトを調整して、過去7日間ではなく過去14日間のコメントを要約できます。

## AI アシスタントでのオブジェクトの要約

オブジェクトの概要を表示するには：

1. 概要を表示するオブジェクトに移動します。
1. 画面の右上隅付近にある&#x200B;**AI アシスタント** アイコン ![AI アシスタント アイコン &#x200B;](assets/ai-assistant-icon.png)をクリックします。
1. AI アシスタントパネルに、次のようなプロンプトを入力します。

   * 3つの文章で要約を入力してください
   * これを要約してください

   AI アシスタントは、オブジェクトの大きさや複雑さによっては、概要を生成するのに少し時間がかかることがあります。

1. AI アシスタントパネルでAIの概要を表示します。

