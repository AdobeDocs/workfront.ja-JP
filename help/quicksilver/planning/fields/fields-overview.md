---
title: Workfront計画フィールドの概要
description: 組織のライフサイクルを反映する新しいフィールドを Adobe Workfront プランニングに追加できます。 フィールドは、レコードタイプの属性です。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: a1ad5ada-5010-4dec-934e-a49a3e28aa5f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/jiru3zJiLp4ucCSjSRkDC-9OFRYvFVtqKz6-uPFNHOc'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '542'
ht-degree: 59%
---
# Workfront計画フィールドの概要

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


{{planning-important-intro}}

組織のライフサイクルを反映する新しいフィールドを Adobe Workfront プランニングに追加できます。 フィールドは、レコードタイプの属性です。


## Adobe Workfront の計画フィールドに関する考慮事項

* レコードを作成できるのは、レコードタイプのページのテーブルビューのみです。 フィールドは、テーブルビューで列として表示されます。 レコードタイプに関連付けられているすべてのフィールドは、レコードページにも表示されます。

  テーブルの列（またはレコードフィールド）の管理については、[テーブルビューの管理](/help/quicksilver/planning/views/manage-the-table-view.md)を参照してください。

  フィールドの管理については、以下の記事も参照してください。

  * [フィールド設定の編集](/help/quicksilver/planning/fields/edit-fields.md)
  * [フィールドを削除](/help/quicksilver/planning/fields/delete-fields.md)

* フィールド名は、レコードタイプに対して一意です。

<!--
<div class="preview">

* Field names have the following restrictions: 

    * They cannot contain brackets, parentheses, colons, braces.
    * They cannot contain formula expressions. For information, see [Formula fields](/help/quicksilver/planning/fields/formula-fields.md).

</div>
-->

* レコードタイプに関連付けられたフィールドは、そのタイプのすべてのレコードに関連付けることができます。<!--will this change and will the fields be available for other record types, too?! Also, the next bullet might need to change too if this one changes -->

* レコードタイプに関連付けられたフィールドは、別のレコードタイプに追加できません。<!-- this will change when they open the Field library tab when creating a field-->

* グローバルレコードタイプに追加されたフィールドは、そのレコードタイプが以前に読み込まれたセカンダリワークスペースに自動的に追加されます。

<div class="preview">

* レコードタイプのセカンダリワークスペースに追加されたフィールドは、セカンダリワークスペースにのみ存在します。 グローバルレコードタイプのプライマリワークスペースには追加されません。

</div>

* 以下の方法で、手動または自動でフィールドを作成できます。

  * 手動：

    * レコードタイプページのテーブルビューに列を追加する場合。 テーブルの列は、レコードタイプに関連付けられるフィールドです。 これらは、レコードのページに表示されるフィールドと同じです。

      フィールドは、レコードのページから作成することはできません。

    * 接続すると、レコードタイプは。 2 つのレコードタイプ間で、または、1 つのレコードタイプと他のアプリケーションのオブジェクトタイプとの間で新しい接続を追加する際に、リンクされるレコードフィールドを作成できます。

      レコードタイプの接続について詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。

    * Workfrontから既存のフィールドを読み込むと、

      詳しくは、[Adobe Workfrontからのフィールドの読み込みを参照してください](/help/quicksilver/planning/fields/import-fields-from-workfront.md)。


  * 自動：

    * レコードタイプを作成する場合：

      * 名前
      * 説明
      * 開始日
      * 終了日
      * ステータス。 レコードのステータスのデフォルト値を以下に示します。
        * 開発
        * 予定
        * アクティブ
        * 完了
        * 保留中

      さらに値を追加したり、既存の値の名前を変更したりできます。

    * テンプレートからワークスペースを作成する場合。

      詳しくは、[ワークスペースの概要](/help/quicksilver/planning/architecture/create-workspaces.md)を参照してください。

    * ExcelまたはCSV ファイルを使用してレコードタイプをインポートする場合。

      詳しくは、[レコードタイプの作成](/help/quicksilver/planning/architecture/create-record-types.md)を参照してください。

* Workfront プランニングフィールドには Workfront からアクセスできません。

* Workfront オブジェクトのフィールドにWorkfront Planningからアクセスできるのは、レコードタイプをWorkfront オブジェクトタイプに接続し、Workfront オブジェクトからリンクまたはルックアップフィールドを追加する場合のみです。 詳しくは、[レコードタイプの接続](/help/quicksilver/planning/architecture/connect-record-types.md)を参照してください。

* ワークスペースに対する管理権限と、そのフィールドが属するレコードタイプがある場合は、自分または他のユーザーが作成したフィールドの設定を表示および更新できます。

* 1 つのレコードタイプに対して最大 500 個のフィールドを設定できます。

* フィールド名は最大 250 文字まで指定できます。

* レコードタイプまたはワークスペースを削除すると、それらに関連付けられたすべてのフィールドとフィールドの値も削除され、復元できなくなります。<!-- this might change with a possible recycle bin solution?!-->
* 数式式の一部であるフィールドを削除すると、数式フィールドが変更されます。
* 数式式を変更すると、その数式フィールドが他の数式フィールドで参照されると、追加の数式も影響を受けます。
