---
product-area: documents
navigation-topic: approvals
title: 承認テンプレートの管理
description: 承認テンプレートを作成した後は、編集、共有、削除できます。
author: Courtney
feature: Work Management, Digital Content and Documents
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 24%
---
# 承認テンプレートの管理

承認テンプレートを作成した後は、そのテンプレートを編集、共有または削除できます。 システム管理者は、誰がテンプレートを作成または共有したかに関係なく、アカウント内のテンプレートを編集、削除および一括削除することもできます。

>[!IMPORTANT]
>
>この記事では、特定のアカウントでのみ利用できる更新済みのドキュメントの承認機能について説明します。 標準の承認プロセスについて詳しくは、[作業承認](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md)にリストされている記事を参照してください。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td><p>従来のWorkfrontストレージを使用して承認を管理する、あらゆるWorkfrontパッケージ</p>
<p>Adobeのクラウドストレージを使用して承認を管理する任意のワークフローパッケージ</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td> <p>標準</p> 
   <p>プラン</p>
   </td> 
  </tr> 
 </tbody> 
</table>

この表の情報について詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## テンプレートを編集

テンプレートを編集するには：

1. 左パネルで&#x200B;**レビューと承認**／**承認テンプレート**&#x200B;をクリックします。
1. Select編集するテンプレートの横にあるチェックボックスをオンにします。 ページの下部にバーが表示されます。
1. バーで、**編集**&#x200B;をクリックします。
1. 必要に応じてテンプレートを更新します。
1. 「**保存**」をクリックします。

作成したテンプレートを編集できます。 システム管理者は、誰がテンプレートを作成したかに関係なく、アカウント内の任意のテンプレートを編集できます。

## テンプレートの共有

デフォルトでは、テンプレートは作成者にのみ表示されます。 特定のユーザーや組織内の全員と共有して、承認をリクエストする際に閲覧、編集、使用することができます。

テンプレートを共有するには、以下のように行います。

1. 左パネルで&#x200B;**レビューと承認**／**承認テンプレート**&#x200B;をクリックします。
1. Select共有するテンプレートの横にあるチェックボックスをオンにします。 ページの下部にバーが表示されます。
1. バーで、**共有**&#x200B;をクリックします。 **承認テンプレートを共有** ダイアログが開きます。
1. 共有ドロップダウンをクリックし、次のいずれかを選択します。

   <table>
   <tr>
   <td><strong>全員と共有</strong></td>
   <td>組織内のすべてのユーザーがテンプレートを表示し、使用できます。</td>
   </tr>
   <tr>
   <td><strong>招待されたユーザーのみがアクセス可能</strong></td>
   <td>テンプレートを表示、編集、使用できるのは、自分と追加するユーザーのみです。 これは、新しいテンプレートのデフォルトです。</td>
   </tr>
   </table>

1. **招待されたユーザーのみが**&#x200B;にアクセスできる&#x200B;**承認テンプレートのアクセス権を**&#x200B;の下に設定した場合は、**ユーザーの検索** フィールドを使用して、アクセス権を付与するユーザーを追加します。
1. 「**共有**」をクリックします。

承認テンプレートリストの&#x200B;**共有**&#x200B;列には、各テンプレートへのアクセス権を持つユーザーが表示されます。 あなたは常にテンプレートの作成者としてリストされ、削除できません。

## テンプレートを削除

作成したテンプレートを削除できます。 システム管理者は、共有設定に関係なく、他のシステム管理者が作成したテンプレートを含む、アカウント内のテンプレートを削除または一括削除できます。

1つ以上のテンプレートを削除するには：

1. 左パネルで&#x200B;**レビューと承認**／**承認テンプレート**&#x200B;をクリックします。
1. Select 1つ以上のテンプレートの横にあるチェックボックス。
1. ページ下部のバーで、**削除**&#x200B;をクリックし、削除を確認します。

>[!WARNING]
>
>テンプレートの削除は永続的です。 システム管理者の場合は、所有していないテンプレートを選択できます。 特に一度に複数のテンプレートを削除する場合は、確認する前にリストを注意深く確認してください。
