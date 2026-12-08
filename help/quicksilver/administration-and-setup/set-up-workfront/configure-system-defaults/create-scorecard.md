---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: スコアカードの作成
description: スコアカードは、プロジェクトが以前に確立されたポートフォリオの条件にどの程度適合するかを測定します。 スコアカードは、多くの場合、組織の使命、価値、戦略的目標を反映しています。通常、Portfolioのマネージャーは、スコアカードの質問と回答を定義し、プロジェクトの優先順位付けと選択の際に、有意義かつ価値のあるものであることを確認します。 [!DNL Adobe Workfront]管理者は、ポートフォリオ マネージャーからの推奨事項に基づいてスコアカードを作成します。
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 89c9b450-72a6-4b72-98d1-22956696543a
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Moddac2gKcXbmssSrzrMMcxuj-7al8Md76Vkjw-CSoY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '868'
ht-degree: 59%
---
# スコアカードを作成

<!--Audited: 11/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->


<span class="preview">このページでハイライト表示されている情報は、まだ一般に利用できない機能を示します。 すべてのユーザーのプレビュー環境でのみ使用できます。 リリースからプレビューの後、高速リリースを有効にしたお客様は、同じ機能を毎月実稼動環境でも使用できます。</span>

<span class="preview">迅速リリースについて詳しくは、[組織での迅速リリースを有効または無効にする](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。</span>



スコアカードは、プロジェクトが以前に確立されたポートフォリオの条件にどの程度適合するかを測定します。 スコアカードは、多くの場合、組織の使命、価値、戦略的目標を反映しています。

ポートフォリオマネージャーは、スコアカードの質問と回答を定義し、プロジェクトの優先順位付けと選択時に、有意義で価値のあるものにすることができます。

[!DNL Adobe Workfront]管理者は、ポートフォリオ マネージャーからの推奨事項に基づいてスコアカードを作成できます。

スコアカードに対して選択した質問と回答は、異なるプロジェクトを比較するための整合値を提供するために、定量化可能である必要があります。

スコアカードは、次の方法で作成できます。

* 最初から
* 既存のものをコピーすることで

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront パッケージ</td> 
   <td><p>WorkfrontまたはWorkflow Prime以降</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td><p>標準</p> <p>プラン</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td>Workfront 管理者である必要があります。 </td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## スコアカードをゼロから作成

{{step-1-to-setup}}

1. **[!UICONTROL スコアカード]**&#x200B;をクリックしてから、**[!UICONTROL 新規スコアカード]**&#x200B;をクリックします。

   「**新しいスコアカード**」ボックスが開きます。

   ![新しいスコアカード ボックス &#x200B;](assets/new-scorecard-350x173.png)

1. **[!UICONTROL スコアカード名]**&#x200B;および&#x200B;**[!UICONTROL 説明]**&#x200B;を指定します。

   スコアカードをプロジェクトに関連付ける際に、名前が表示されます。 説明は、スコアカードリストのスコアカード名の横に表示されます。

1. **[!UICONTROL 質問を追加]**&#x200B;ドロップダウンメニューをクリックして、[!UICONTROL スコアカードの質問]セクションを開き、質問に関する次の情報を指定します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL Question]</td> 
      <td>スコアカードに含める質問を入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Points]</td> 
      <td>この質問に対して可能な最大ポイントを入力します。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Negative Points]</td> 
      <td>このオプションを選択して、[!DNL Workfront] は、可能なポイントの合計から減算する必要があることを示します。 スコアカードの最大可能ポイント数に負のスコアを追加することはできません。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL Display Type]</td> 
      <td>ユーザーが 0 ～ 100 の任意の値を指定できるスコアカードに数値フィールドを表示する場合、「<strong>[!UICONTROL Value(0-100)]</strong>」を選択します。<p>または、ユーザーがこのコントロールを使用して指定できる回答を作成するには、「<strong>[!UICONTROL Drop Down]</strong>」または「<strong>[!UICONTROL Radio Buttons]</strong>」を選択します。 <strong>[!UICONTROL Add Answer]</strong>をクリックし、満たされた場合に、この回答に対する割合ポイントの<strong>[!UICONTROL Value]</strong>を入力します。 100％を選択すると、この質問に割り当てられたポイント数が完全に達成されます。 この回答が、この質問に割り当てられたポイントの総数の一部のみを占めることを示す場合は、割合（％）の値を低くします。 例えば、質問が 10 ポイントで評価され、この回答で 5 ポイントを獲得したい場合、値として 50％を選択します。</p>
      <p>この回答がデフォルトの回答であることを示す場合、「<strong>[!UICONTROL Default]</strong>」を選択します。</strong></p>
     </tr> 
    </tbody> 
   </table>

1. 「**[!UICONTROL 質問の追加]**」をクリックして、スコアカードに質問や回答を追加するには、同じ手順に従います。

   >[!NOTE]
   >
   >スコアカード内の質問を正しい順序でドラッグ＆ドロップすることで並べ替えることができます。

1. 「**[!UICONTROL 保存]**」をクリックします。

   これにより、スコアカードが作成され、プロジェクトマネージャーはそれをプロジェクトのビジネスケースに添付できます。


1. <span class="preview"> （オプション）スコアカードを編集するには、スコアカードのリストでスコアカードを選択し、リストの下部にある&#x200B;**編集** ![&#x200B; スコアカードを編集](assets/edit-scorecard-icon.png)をクリックします。</span>

1. <span class="preview"> （オプション）スコアカードを削除するには、スコアカードのリストでスコアカードを選択し、リストの下部にある&#x200B;**削除** ![&#x200B; スコアカードを削除](assets/delete-scorecard-icon.png)をクリックします。</span>

## 既存のスコアカードのコピー

スコアカードを作成するには、既存のスコアカードをコピーして編集します。

{{step-1-to-setup}}

1. 左側のパネルで「**[!UICONTROL スコアカード]**」をクリックします。
1. リスト内のスコアカードをSelectし、スコアカード リスト <span class="preview">の上部にある&#x200B;**コピー**&#x200B;または&#x200B;**コピー** ![&#x200B; スコアカード アイコン &#x200B;](assets/copy-scorecard-icon.png)をリスト </span>の下部でクリックします。

   **コピー** スコアカード ボックスが開きます。

   ![&#x200B; スコアカード ボックスをコピー](assets/copy-scorecard-box.png)

   >[!TIP]
   >
   >スコアカードの名前がボックスのタイトルに表示されます。

1. 次の情報を指定します。

   * **スコアカード**: スコアカードの名前を更新します。  デフォルトでは、名前は次の形式に従って自動的に更新されます。

     `Original scorecard name (Copy)`
   * **説明**: スコアカードに関する追加情報を入力します。
1. 「**保存**」をクリックします。

   これにより、元のスコアカードと同じ情報を持つ新しいスコアカードが作成されます。 プロジェクトマネージャーは、プロジェクトのビジネスケースにデータを添付できます。
1. （オプション）「**書き出し**」をクリックし、**CSV**&#x200B;または&#x200B;**XLSX**&#x200B;を選択して、スコアカードのリストをカンマ区切りまたはExcel ファイルに書き出します。

## プロジェクトへのスコアカードの適用

スコアカードが [!DNL Workfront] 管理者によって作成された後に、プロジェクトへの[!UICONTROL 管理]権限を持つユーザーは、プロジェクトにスコアカードを適用することができます。

プロジェクトのビジネスケースを作成する際に、スコアカードをプロジェクトに追加します。 プロジェクトへのスコアカードの追加について詳しくは、[プロジェクトへのスコアカードの適用およびアラインメントスコアの生成](../../../manage-work/projects/define-a-business-case/apply-scorecard-to-project-to-generate-alignment-score.md)を参照してください。

プロジェクト権限について詳しくは、[&#x200B; [!DNL Adobe Workfront]](../../../workfront-basics/grant-and-request-access-to-objects/share-a-project.md) でのプロジェクトの共有を参照してください。


