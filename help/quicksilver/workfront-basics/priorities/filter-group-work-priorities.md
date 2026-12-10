---
navigation-topic: get-started-with-workfront
title: 作業のフィルタリング、グループ化、並べ替えを優先度で行う
description: フィルターを使用して自分で探している作業を見つけ、グループ化を適用して整理することができます。
author: Courtney
feature: Get Started with Workfront
recommendations: noDisplay, noCatalog
exl-id: 8eb9dcaf-bba3-466d-b06d-5383991bc4ea
TQID: 'https://experienceleague.adobe.com/PNUMhekotNpz3n3bmmwWdH6fRL1-6b0T0PNwQIeR8Eg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 14%
---
# 作業のフィルタリング、グループ化、並べ替えを優先度で行う

フィルターを使用して目的の作業を見つけ、グループ化を適用して整理することができます。

「優先度」には、割り当てられた作業項目が表示されます。 チームに割り当てられた作業項目は、優先順位ワークリストに表示できません。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

この記事の手順を実行するには、次のアクセス権が必要です。

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront パッケージ</strong></td> 
   <td> <p>任意</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront プラン</strong></td> 
   <td> 
   <p>リクエスト以上</p>
   <p>コントリビューター以上</p> 
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>アクセスレベル設定</strong></td> 
   <td> <p>更新先のオブジェクトに対する表示または編集アクセス権</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>オブジェクト権限</strong></td> 
   <td> <p>オブジェクトに対する表示アクセス権</p></td> 
  </tr> 
 </tbody> 
</table>

*詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 標準フィルターを使用した作業のフィルター

割り当てられたタスクやイシューは、フィルタリングすることができます。

{{step1-to-priorities}}

1. ワークリストの左上にある「**フィルター**」をクリックします。
1. **標準フィルター** セクションで、1つ以上のフィルターを選択して、作業項目を絞り込みます。
   ![フィルター](assets/filter-060226.png)

   +++展開すると、使用可能なフィルターに関する詳細情報が表示されます
   <table>
     <tbody>
      <tr>
      <th>フィルター</th>
      <th>説明</th>
      </tr>
       <tr>
         <td>作業中</td>
         <td>現在作業中の項目を表示</td>
       </tr>
       <tr>
         <td>開始準備完了</td>
         <td>次の項目を表示 
         <ul>
         <li>不完全な先行タスクやタスクの制約はない</li>
         <p>and</p>
         <li>予定開始日は過去または最大2週間後です</li>
         </ul>
         </td>
       </tr>
       <tr>
         <td>準備未完了</td>
         <td>を持つ項目を表示します
          <ul>
         <li>アイテムの作業を妨げる不完全な先行タスクまたはタスクの制約</li></ul>
         <p>または</p>
         <ul>
         <li>予定開始日から2週間以上経過した後</li>
         </ul>
          </td>
       </tr>
       <tr>
         <td>リクエスト日</td>
         <td>作業を開始していない問題を表示します</td>
       </tr>
       <tr>
         <td>完了</td>
         <td>過去2週間以内に完了した作業を表示します。 このフィルターオプションには承認は含まれません。</td>
       </tr>
       <tr>
          <td>プロジェクト</td>
          <td>割り当てられたタスクまたは問題を含むプロジェクトを表示します</td>
       </tr>
       <tr>
          <td>期日</td>
          <td>予定完了日別に作業を表示します</td>
       </tr>
       <tr>
          <td>マイフォーカス</td>
          <td>フォーカスレベルが割り当てられたタスクまたはイシューが表示されます。 フォーカスレベルは、個々のユーザーが割り当て、管理します。</td>
       </tr>
       <tr>
          <td>ステータス</td>
          <td>新規、進行中、完了の各ステータスのタスクまたはイシューを表示します。</td>
       </tr>
     </tbody>
   </table>

   +++

1. （オプション）「**デフォルトに戻る**」をクリックして、選択をリセットします。

## スマートフィルターを使用した作業のフィルタリング

自然言語を使用して作業をすばやくフィルターできます。

>[!NOTE]
>
>この機能は、AI アシスタントを使用して統合Adobe エクスペリエンスを利用しているお客様のみが利用できます。 AI アシスタントについて詳しくは、[AI アシスタントの概要](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)を参照してください。

{{step1-to-priorities}}

1. ワークリストの左上にある「**フィルター**」をクリックします。
1. **スマートフィルター**&#x200B;をクリックします。
1. 作業をフィルタリングする方法を入力します。

   例えば、次のように入力できます。

   * *遅延タスクを表示*
   * *最重要課題を表示*
   * *本日期日の作業を表示*

## 作業のグループ化

{{step1-to-priorities}}

1. ワークリストの左上にある「**グループ化**」をクリックします。
1. Select a グループ化によるワークリストの整理。

![グループ](assets/groupings-060226.png)

+++ 展開すると、使用可能なグループに関する詳細情報が表示されます

| グループ | 説明 |
|-----------|-------------|
| プロジェクト | プロジェクトごとにアイテムをグループ化できます。 |
| 期日 | これにより、アイテムの期限にもとづいて分類できます。 期日は、予定完了日によって決まります。 |
| マイフォーカス | 割り当てたフォーカスレベルにもとづいてアイテムをグループ化できます。 |
| ステータス | これにより、アイテムが「新規」、「進行中」、「完了」などのステータスでグループ化されます。 <br><b> メモ </b>：現時点では、優先度でカスタムステータスを使用することはできません。 |

+++

### マイ優先度またはステータス別にグループ化する場合の作業項目のドラッグ&amp;ドロップ

マイ優先度またはステータスでグループ化する場合は、個々の作業項目をカテゴリ間でドラッグ&amp;ドロップできます。

1. **ステータス**&#x200B;または&#x200B;**自分のフォーカス**&#x200B;で作業をグループ化します。
2. 作業項目にカーソルを合わせて&#x200B;**ドラッグ** アイコンをクリックし、目的のカテゴリに移動します。
   ![&#x200B; ドラッグ アイコン &#x200B;](assets/drag-and-drop.png)

## 作品の並べ替え

### グループ化して並べ替え

グループ内で作業を並べ替えるには、**グループ化**&#x200B;を開き、昇順または降順で並べ替えるかどうかを選択します。

![&#x200B; グループで並べ替え](assets/sort-in-groups.png)

### 列を並べ替え

個々の列を並べ替えるには、列に移動し、下向き矢印をクリックします。

![列の下向き矢印](assets/sort-columns.png)

### すべてのグループセクションを展開または折りたたむ

すべてのグループセクションを展開または折りたたむには、**グループ**&#x200B;を開き、グループ化が折りたたまれている場合は「**すべて展開**」、グループ化が展開されている場合は「**すべて折りたたむ**」をクリックします。

![&#x200B; グループを展開または折りたたむ](assets/expand-collapse-groups.png)
