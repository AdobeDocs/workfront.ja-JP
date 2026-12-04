---
product-area: documents
navigation-topic: create-proofs-within-workfront
title: ドキュメント用のプルーフを作成する
description: ドキュメントを Workfront にアップロードする際に、そのドキュメントのプルーフを生成できます。 Adobe Workfront に既にアップロードされているドキュメントのプルーフや、既に Workfrontにある新しいバージョンのプルーフを生成することもできます。
author: Courtney
feature: Digital Content and Documents
exl-id: 609e95fa-1fb3-4cc4-9ee8-403fd2f30e10
TQID: 'https://experienceleague.adobe.com/Pn0eWLEK9gi1eqztoZCg-aR9s7zm60M-SLkRudYGdnU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9405aecd5043a8e626e5999461c28f08f81ae249
workflow-type: tm+mt
source-wordcount: '651'
ht-degree: 92%
---
# ドキュメント用のプルーフを作成する

<!-- Audited: 1/2024 -->

ドキュメントを Workfront にアップロードする際に、そのドキュメントのプルーフを生成できます。

Adobe Workfront に既にアップロードされているドキュメントのプルーフや、既に Workfrontにある新しいバージョンのプルーフを生成することもできます。

<!--
If a proof fails to generate after following the steps described in the following sections, see [Troubleshoot proof creation failures](../../../review-and-approve-work/proofing/tips-tricks-and-troubleshooting/troubleshooting-proof-creation-failures.md).
-->

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> 
   <p>任意 </p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td> 
   <p>標準</p>
   <p>作業または計画</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">プルーフ権限プロファイル </td> 
   <td>マネージャー以上</td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>ドキュメントへのアクセスを編集</p> </td> 
  </tr> 
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## ドキュメントのアップロードとプルーフの作成

1. 新しいプルーフを作成するプロジェクト、タスクまたはイシューに移動します。
1. 「**ドキュメント**」タブをクリックします。
1. 左側のパネルで「ドキュメント ![&#x200B; ドキュメント」アイコン &#x200B;](assets/document-icon.png)をクリックします。
1. 「**新規追加**」をクリックし、表示されるメニューで「**プルーフ**」をクリックします。

   >[!TIP]
   >
   >ユーザープロファイルで「**ドキュメントのアップロード時にプルーフを自動生成**」を有効にして、この処理を自動化します。 詳しくは、[設定の設定](../../../workfront-basics/manage-your-account-and-profile/configuring-your-user-profile/configure-my-settings.md)を参照してください。 <br>
   >この設定は、ドキュメントがAdobe Experience Manager Assetsにリンクされたフォルダーにアップロードされている場合は機能しません。 詳しくは、「[Experience Manager AssetsまたはAssets Essentials用のリンクされたアセットの校正](/help/quicksilver/documents/adobe-workfront-for-experience-manager-assets-essentials/proof-linked-asset-aem.md)」を参照してください。

1. 表示される&#x200B;**新規プルーフ**&#x200B;ページで、以下の操作を実行できます。

   * [基本ワークフローを使用した詳細なプルーフの作成](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [自動ワークフローを使用した高度なプルーフの作成](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## ドキュメントのアップロードとプルーフの新しいバージョンの作成

1. 既存のプルーフの新しいバージョンを作成するプロジェクト、タスクまたはイシューを開きます。
1. 「**ドキュメント**」タブをクリックします。
1. 新しいバージョンを追加するドキュメントを選択します。
1. **新規追加**／**バージョン**／**プルーフ**&#x200B;の順にクリックします。
1. 表示される&#x200B;**新規プルーフバージョン**&#x200B;ページで、以下の操作を実行できます。

   * [基本ワークフローを使用した詳細なプルーフの作成](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md)
   * [自動ワークフローを使用した高度なプルーフの作成](../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md)

## ドラッグ＆ドロップを使用した新しいバージョンの簡単なプルーフの生成

ファイルシステム（デスクトップなど）からドキュメントをドラッグ&amp;ドロップして、新しいプルーフまたは既存のプルーフの新しいバージョンを作成できます。 プルーフには、プルーフを新規作成するか新しいバージョンを作成するかに応じて、次の設定が含まれます。

* **新規プルーフ**：自分とのみ共有される、簡単なプルーフを作成します。 プルーフの作成後に共有設定を変更できます（[プルーフの設定を編集](../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md)を参照）。

* **既存のプルーフの新しいバージョン**：以前のバージョンと同じプルーフ設定を持つ新しいバージョンが作成されます。

ドラッグ&amp;ドロップを使用して新しいプルーフまたは新しいプルーフバージョンを生成するには：

1. 説明に従って、プルーフが自動的に生成されるように設定されていることを確認します。
1. [ファイルシステムからAdobe Workfrontにドキュメントを追加する](../../../documents/adding-documents-to-workfront/add-documents-from-file-system.md)に進みます。これは、ドキュメントをドラッグ&amp;ドロップで追加する方法を説明します。 

## 既存ドキュメントのプルーフの作成

1. プルーフが必要なプロジェクト、タスク、またはイシューに移動し、**ドキュメント**&#x200B;セクションをクリックします。
1. ドキュメントにポインタを合わせて、ドキュメント名の下に表示される&#x200B;**プルーフを作成**&#x200B;リンクをクリックします。

   >[!NOTE]
   >
   >ユーザープロファイルで&#x200B;**ドキュメントのアップロード時にプルーフを自動的に生成**&#x200B;を有効にしている場合、システムはシンプルなプルーフを自動的に作成します。

1. 以下のうちのいずれかを選択します。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">シンプルなプルーフ</td> 
      <td>このオプションを選択すると、ワークフローが添付されていないプルーフが作成され、デフォルトのプルーフ設定が適用されます。 プルーフの作成後に、デフォルトのプルーフ設定をアップデートしたり、ワークフローを追加したりすることができます。 プルーフの設定について詳しくは、<a href="../../../review-and-approve-work/proofing/managing-proofs-within-workfront/edit-proof-settings.md" class="MCXref xref">プルーフの設定を編集</a>を参照してください。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">高度なプルーフ</td> 
      <td> <p>このオプションを使用すると、基本的または高度なワークフローを設定し、作成するプルーフの設定を変更できます。 詳しくは、次を参照してください。 </p> 
       <ul> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/configure-basic-proof-workflow.md" class="MCXref xref">基本ワークフローを使用した高度なプルーフを作成</a> </p> </li> 
        <li> <p><a href="../../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-automated-proof-workflow.md" class="MCXref xref">自動ワークフローを使用した詳細プルーフの作成</a> </p> </li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>
