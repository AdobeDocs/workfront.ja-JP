---
product-area: projects
navigation-topic: create-tasks
title: タスクの作成の概要
description: プロジェクトを作成した後でのみ、プロジェクト内でタスクを作成できます。
author: Alina
feature: Work Management
exl-id: 7bd6578e-9288-4793-ba07-a0c126c479b9
TQID: https://experienceleague.adobe.com/-xOLBxAGitQAXXRxHSr6R9mv-2hfuLOq0VZKB2TzuqI
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0b888ca2331d2564924477e02226e08d3ec6ceb0
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 90%
---
# タスクの概要の作成

プロジェクトを作成した後でのみ、プロジェクト内でタスクを作成できます。

例えば、プロジェクトを作成した後に、タスクを追加して変更し、プロジェクト計画を整理することができます。 プロジェクトの作成について詳しくは、[プロジェクトの作成](../../../manage-work/projects/create-projects/create-project.md)を参照してください。 タスクの作成について詳しくは、[プロジェクトでのタスクの作成](../../../manage-work/tasks/create-tasks/create-tasks-in-project.md)を参照してください。

この記事では、タスクを作成する際に適用される考慮事項、制限、デフォルトについて説明します。

## プロジェクトでタスクを作成する方法

以下の方法で、プロジェクトでタスクを作成できます。

* （[プロジェクトでのタスクの作成](../../../manage-work/tasks/create-tasks/create-tasks-in-project.md)の説明に従って）最初から。
* （[タスクのコピーと複製](../../../manage-work/tasks/manage-tasks/copy-and-duplicate-tasks.md)の説明に従って）タスクを同じプロジェクトにコピーするか、新しいプロジェクトにコピーするか、あるいは同じプロジェクトでタスクをコピーします。
* （[タスクの移動](../../../manage-work/tasks/manage-tasks/move-tasks.md)の説明に従って）プロジェクト間でタスクを移動します。

## タスク作成に関する制限

正しいアクセス権と権限を持っている場合は、プロジェクトでタスクを作成できます。 ただし、以下のような場合には、タスクを作成できない可能性があります。

* Adobe Workfront 管理者またはグループ管理者が、プロジェクト設定エリアで、完了または停止のステータスにあるプロジェクトへのタスクの追加を有効にする必要がある。 プロジェクト環境設定について詳しくは、[システム全体のプロジェクト環境設定の設定](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)を参照してください。
* 承認待ちのプロジェクトにはタスクを追加できません。

## プロジェクトで許可されるタスクの最大数

1 つのプロジェクトには、最大 5,000 個のタスクを含めることができます。 制限値に近づいた場合、制限値に達した場合、制限値を超えようとした場合には、プロジェクトに警告メッセージが表示されます。

この制限が適用された場合のプロジェクトのタスク数に応じて、Workfront インスタンスで 1 つのプロジェクトにおいて 5,000 個を超えるタスクが許可される場合があります。

1 つのプロジェクトに 5,000 個を超えるタスクを含めることができる場合は、以下の点に注意してください。

* Workfront 環境のタスク制限は、最大のプロジェクトの現在のタスク数に 10％を加えた値に設定されます。

  例えば、Workfront インスタンス内のプロジェクトに 10,000 のタスクが含まれている場合、Workfront インスタンス全体のそれぞれのプロジェクトの制限は 11,000 タスクになります。

* 小規模なプロジェクトでは、パフォーマンスが向上し、大規模なプロジェクトに伴う管理上の課題が、最小限に抑えられます。

## タスクをプロジェクトに追加する際のタスクのデフォルト

タスクの作成時に Workfront が自動的にアップデートするデフォルト情報には、次の 2 つのタイプがあります。

* システムレベルのデフォルト情報

  Workfront管理者またはグループ管理者は、プロジェクト環境設定の「タスクと問題」領域で、タスクのシステムレベルのデフォルトを設定します。 タスクとイシューの環境設定について詳しくは、[システム全体のタスクとイシューの環境設定を行う](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)または[グループのタスクとイシューの環境設定を行う](../../../administration-and-setup/manage-groups/create-and-manage-groups/configure-task-issue-preferences-group.md)を参照してください。

* プロジェクトレベルのデフォルト情報

  このセクションの残りの部分では、プロジェクトレベルのデフォルトについて説明します。プロジェクトマネージャは、プロジェクトに追加されるすべての新しいタスクを定義することができます。

プロジェクトにタスクを追加する際、プロジェクトの設定に応じて、Workfront は自動的に承認プロセスまたはカスタムフォームをタスクに添付する場合があります。

デフォルトで追加するようにプロジェクトを設定する方法について詳しくは、[プロジェクトの編集](../../../manage-work/projects/manage-projects/edit-projects.md)の記事にある「タスク」の節を参照してください。

プロジェクトレベルでプロジェクトに追加されたタスクに関連付けるデフォルト情報を定義する場合は、以下の点に注意してください。

* タスク承認プロセスとカスタムフォームのデフォルト設定を定義するには、プロジェクトに対する管理権限が必要です。
* すべての新規タスクは、承認プロセスと、プロジェクトの編集時に定義されたカスタムフォームを使用して作成されます。
* これらのデフォルト設定は、タスクを編集ボックスを使用してタスクを追加する場合に変更できますが、インライン編集でタスクを追加する場合は変更できません。
* テンプレート内でタスクの承認プロセスとカスタムフォームを定義できます。

  * このテンプレートからプロジェクトを作成すると、承認プロセスとカスタムフォームが自動的にプロジェクトに適用されます。
  * テンプレートを既存のプロジェクトに添付すると、元のタスク承認プロセスとカスタムフォーム設定（定義されている場合）がプロジェクトに保持されます。 定義されていない場合は、テンプレートからの設定がプロジェクトの設定になります。
  * テンプレートを既存のプロジェクトに添付すると、テンプレートからプロジェクトに追加されたタスクは、プロジェクトのタスク設定に関係なく、テンプレートにある承認プロセスとカスタムフォームの設定を保持します。

  テンプレートをプロジェクトに添付する方法について詳しくは、[プロジェクトへのテンプレートの添付](../../../manage-work/projects/create-and-manage-templates/attach-template-to-project.md)を参照してください。

* プロジェクトをコピーすると、タスクのデフォルト設定が新しいプロジェクトに転送されます。

  プロジェクトのコピーについて詳しくは、[プロジェクトをコピー](../../../manage-work/projects/manage-projects/copy-project.md)を参照してください。

* プロジェクトから別のプロジェクトにタスクをコピーし、コピー先のプロジェクトのタスクのデフォルト設定が異なる場合、コピーされたタスクは、コピープロセスでクリアされない限り、元のプロジェクトのデフォルト設定を保持します。
* 同じプロジェクトでタスクを複製すると、カスタムフォームと承認プロセスが複製したタスクに転送されます。

  タスクのコピーと複製について詳しくは、[タスクをコピーおよび複製](../../../manage-work/tasks/manage-tasks/copy-and-duplicate-tasks.md)を参照してください。

* タスクを別のプロジェクトに移動すると、新しいプロジェクトのタスクのデフォルト設定に関係なく、デフォルトのタスク設定が元のプロジェクトのタスクに保存されます。

  タスクの移動について詳しくは、[タスクの移動](../../../manage-work/tasks/manage-tasks/move-tasks.md)を参照してください。

* 組織で従来のWorkfront ストレージとAdobe クラウドストレージの両方を使用している場合は、従来のWorkfront ストレージプロジェクトからAdobe クラウドストレージプロジェクトにタスクを移動またはコピーできます。 Adobe クラウドストレージプロジェクトから従来のWorkfront ストレージプロジェクトにタスクを移動またはコピーすることはできません。

  詳しくは、[Adobe クラウドストレージ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)の[&#x200B; オブジェクトポータビリティ &#x200B;](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)を参照してください。
