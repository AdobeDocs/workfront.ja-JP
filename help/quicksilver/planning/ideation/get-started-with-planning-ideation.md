---
title: Adobe Workfront計画のためのアイデア創出スペースの基本を学ぶ
description: Adobe Workfront Planningでは、キャンペーンを開始する前にアイデアを立案するための機能が追加されました。 AIを活用して、データと直接入力を具体的な計画に変換し、情報にもとづいた出発点を空白ページの代わりに提供します。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1588'
ht-degree: 2%
---

# Adobe Workfront Planningのアイデア創出スペースの基本を学ぶ

<!--
Should we add a new Feature to ExL for "Strategic Ideation"?
-->

<!--
information in this article come from this document, in addition to my notes for this project up to August 31, 2026:
https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B513DE769-B70B-4040-8C9E-6A9B8E3167BB%7D&file=getting-started-catalyze.docx&action=default&mobileredirect=true
-->

<span class="preview">このページの情報は、まだ一般に提供されていない機能を指します。 これは、**アイデア創出スペース Beta** プログラムの一部としてのみ使用できます。</span>\
</span>

>[!IMPORTANT]
>
>ここでは、Adobe Workfront計画について説明します。 Workfront Planningにアクセスするには、追加のPlanning パッケージを購入する必要があります。
>
>ここで説明する機能は、組織がスタンドアロン製品としてWorkfront Planningを購入した場合は使用できません。
>
>Workfront計画の一般的な詳細については、[Adobe Workfront計画の基本を学ぶ](/help/quicksilver/planning/general/planning-overview.md)を参照してください。
> 
>

<!--
Future - when they make it available in Planning: replace the above with this OR ... insert the snippet:

>[!IMPORTANT]
>
>The information in this article refers to Adobe Workfront Planning which your organization can purchase either as an Adobe Workfront package or a standalone product. 
>
>Not all capabilities included in the Planning package are available to Workfront Planning when it is purchased as a standalone product. 
>
>For general information about Workfront Planning, see [Get started with Adobe Workfront Planning](/help/quicksilver/planning/general/planning-overview.md).
> 
>For information about Workfront Planning as a standalone product, see [Get started with Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/planning-sta-overview.md). 
>
-->

Adobeのアイデア創出スペースは、Workfront Planningに直接ビルトインされた、AdobeのAIを活用した戦略的アイデア出し機能です。 これにより、マーケティング部門は、データにもとづいた体系化されたキャンペーン戦略の出発点を得ることができます。手作業による調査や推測は、組織の実際のパフォーマンス履歴にもとづいてAIが生成したブリーフに置き換えることができます。

WorkfrontプランニングまたはWorkfrontメインメニューからのみアクセスできるアイデア創出スペースは、キャンペーンのライフサイクルの最前線に位置し、プランニング、プロダクション、デリバリーの前に構築され、チームが作業を計画および実行するWorkfrontプランニングワークスペースに直接送られます。

アイデア創出スペースでは、Adobe Enterprise CX Coworkerを利用してブリーフを生成し、後でプランニングレコードに変換したり、PDFとしてダウンロードしたりできます。

## 製品の可用性

変更される可能性のあるアイデア立案スペースのリリース予定タイムラインには、次のマイルストーンが含まれます。

* **閉じたBeta:** 2026年7月に、少数のお客様向けにリリースされました。

  アイデア創出スペースは、参加のお客様の本番環境で利用できます。
* **Betaを開く：** 2026年11月12日を目標としています。 これはオプトインオファーであり、オプションを積極的にオプトアウトするのではなく、オプションを積極的にオンにする必要があります。

  アイデア創出スペースは、実稼動環境、プレビュー環境、およびサンドボックス環境で、他のすべての要件を満たすすべてのユーザーが利用できます。

* **一般提供：** 2027年2月1日を目標としています。

## 製品の適格性の要件

<!--section duplicated here: help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md-->

>[!NOTE]
>
>アイデア創出スペースにアクセスするために個別のログインは必要ありません。 Workfront Planningをお持ちの場合は、Workfrontにログインするとすぐに利用できます。
>
>アイデア出しスペースを使用するために必要なアクセスについて詳しくは、「[&#x200B; アイデア出しスペースを使用するために必要なアクセス &#x200B;](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)」を参照してください。

組織が次のアクセス権を持っている場合は、アイデア創出スペースにアクセスできます。

* クラウドプロバイダー：

  * Amazon Web Services（AWS）

    AzureおよびGCP プロバイダーはサポートされていません。

* 導入製品：

  * Adobe WorkfrontとWorkfront計画
  * WorkfrontのCX Enterprise Coworker

    >[!IMPORTANT]
    >
    >CX Enterprise Coworkerは現在、ヘルスケアや金融などの機密性の高いデータを扱う企業では利用できません。
    >
    >これらの企業ではAI アシスタントを利用できますが、Coworkerを導入していないWorkfrontのお客様はアイデア創出スペースを利用できません。

* Adobe パッケージ：<!--Et wanted the Coworker added to these-->

  * Open Beta リリース（2026年11月12日以降）では、次の要件が満たされている必要があります。

    * Adobe CX Enterprise Coworkerがアクティブ化されたWorkfront計画パッケージを含むAdobe Workfront Workflow パッケージ

  * 一般提供リリース（2027年2月1日を対象）の後、次のいずれかになる可能性があります。

    * Workfront計画パッケージを含むAdobe Workfront Workflow パッケージ
    * スタンドアロン製品としてのAdobe Workfront計画

    両方のパッケージでAdobe CX Enterprise Coworkerがアクティブ化されている必要があります

* Adobe Workfront ライセンス：

  * ワークフローおよびプランニング システム管理者または標準ライセンス ユーザー

詳しくは、「[&#x200B; アイデア創出スペースを使用するために必要なアクセス &#x200B;](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)」を参照してください。

<!--not required anymore: * Adobe GenStudio for Performance Marketing-->

<!-- only required for closed beta, see below: * Adobe Customer Journey Analytics-->

<!--
No longer required or recommended, per Et:

In addition to above requirements, you must also meet the following criteria to participate in the Closed Beta program: 

* Have an active Adobe Customer Journey Analytics (CJA) account with campaign tracking in place
* Have multi-channel campaigns with a repeatable planning process
* Actively use Workfront Planning for marketing operations
* Have at least one identified strategist or ideation user who will be the primary Ideation space user
-->

## アイデア創出スペースへのアクセス

アイデア創出スペースにアクセスするには：

1. この記事の「[製品要件](#product-requirements)」の節で説明されているように、製品要件を満たしていることを確認してください。
1. Adobeのアカウント担当者に連絡して、クローズドBetaへの参加に関心を示すか、利用可能になった時点でOpen Betaに参加します。

   システム管理者はデフォルトでアイデア創出スペースにアクセスでき、Open Betaでアイデア創出スペースが使用可能になったときにアイデア創出スペースを削除することはできません。 次のいずれかの環境で、他のすべてのユーザーに対してオンにすることができます。

   * 実稼動
   * プレビュー
   * カスタムサンドボックス

1. システム管理者は、次の操作を行います。

   * システム環境設定の「同僚とMCP ツール」設定をオンにして、会社全体で同僚にアクセスできるようにします。
   * アクセスレベルのStandard ライセンスユーザーに対して、次の設定をオフにします。
     * Workfrontの CX Coworker パネルを無効にする
     * アイディエーションスペースを無効にする

   アイデア出しスペースの使用について詳しくは、次の記事も参照してください。

   * [アイデア創出スペースの利用に必要なアクセス](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)
   * [アイデア立案スペースの概要からプランニングレコードを作成](/help/quicksilver/planning/ideation/create-records-in-ideation-space-for-planning.md)
   * [アイデア創出スペースでブリーフを作成する](/help/quicksilver/planning/ideation/create-briefs-in-ideation-space.md)
1. Beta契約に同意する。

   これはベータプログラム中の要件です。 ベータプログラムの条件に同意しない限り、アイデア創出スペースを使用することはできません。

   契約書に同意する場合は、組織ではなく、ユーザーに対して行います。 各ユーザーは、契約書に個別に同意する必要があります。

1. （推奨）最初のキャンペーンを特定：更新する最近のキャンペーン、またはゼロから作成する新しいキャンペーン。

## アイデア創出スペースを探す

適切な製品、パッケージ、およびシステムとアクセスレベルが設定されていることを確認したら、WorkfrontとWorkfront計画の複数の領域にアイデア創出スペースを配置できます。

>[!TIP]
>
>レイアウトテンプレートを使用して、アイデア創出スペース領域をメインメニューから削除することはできません。
>
>ユーザーによるアイデア創出スペースへのアクセスをブロックする方法について詳しくは、「[&#x200B; アイデア創出スペースを使用するために必要なアクセス &#x200B;](/help/quicksilver/planning/ideation/access-needed-to-use-ideation-space.md)」を参照してください。
>

Workfrontの次の領域にあるアイデア創出スペースにアクセスします。

* Workfrontのメインメニューで、アイデア創出スペース領域を開きます

  ![&#x200B; メインメニューのアイデア創出スペース領域](assets/ideation-space-area-icon-in-main-menu.png)

* Workfront Planningで、新しいレコードを手動で追加する場合

  新しいレコードを追加する![&#x200B; アイデア創出スペース &#x200B;](assets/ideation-space-in-planning-new-record.png)

* Workfront Planningで、既存のレコードを編集する際に

  ![&#x200B; レコード詳細ページのアイデア創出スペース &#x200B;](assets/ideation-space-button-in-details-page.png)

>[!IMPORTANT]
>
>アイデア創出スペースを起動するポイントによって、ブリーフの構造が決まります。 次のシナリオが存在します。
>
>* Planningの「新規レコード」ボタンから起動すると、概要には、最初のレコードタイプと同じフィールドが含まれます。
>
>* 計画既存レコードから起動すると、レコードと同じ値を持つ同じフィールドが概要に含まれます。
>
>* Workfrontのメインメニューから起動すると、カンバスにアップロードしたファイルのフィールドと情報が概要に含まれます。


## アイデア創出スペースとAdobe CX Enterprise Coworker

アイデア創出スペースでは、Adobe CX Enterprise Coworkerをプロンプトインターフェイスとして使用しています。

利用者は、たった一発の結果を得るのではなく、フォローアップで質問し、会話で概要を絞り込むことができます。

ブリーフがAdobe Workfrontプランニングのレコードに関連付けられている場合、基礎となるプランが維持されるように、Coworkerはブリーフの上書きを控えます。 Workfront Planningに概要を書き出す場合にのみ、レコードが上書きされます。

<!--
Previous intro but oped for the more direct one above: 
The Ideation space is a collaborative strategic marketing ideation tool for brand and product marketers to build stronger campaigns faster and with better team alignment. It grounds AI suggestions in real-marketing context — past briefs, performance data, audience insights, brand guidelines, and existing campaign assets — so results are relevant, not generic.

Ideation space works exclusively with the CX Enterprise Coworker for Workfront as the prompting agent for all its capabilities. 
-->

アイデア出しスペースで使用する場合のCoworkerの機能の一部を次に示します。

* What-if分析を実施して、様々なキャンペーンテーマやメッセージを比較したり、戦略的方向性をテストしたりします
* ドキュメントやソーシャルインサイトのアップロード
* 作成する概要に関連するweb コンテンツにアクセスします
* キャンペーン目標の定義
* オーディエンスインサイトの概要を取得
* オーディエンスのペルソナの生成
* キャンペーンメッセージの立案
* AI プロンプトを使用して、テキスト、画像、ファイル、チャート、insightカードを生成し、大規模なビジュアルキャンバスで作業できます
* カードを整理、修正、拡張し、最終的にキャンペーンブリーフに変換します
* ブリーフが完成する前に、アイデアを追加したり、特定のキャンバス項目にコメントを残したり、付箋を使ってフリーフォームのアイデアを書き出したりできる、複数のユーザーと共同作業を行うことができます
* アイデア出しスペースでCoworkerを使用する場合は、次のベストプラクティスをお勧めします。

  * **具体的であること**。 より豊富なキャンペーン説明により、より関連性が高く、より根拠のあるカードを生み出すことができます。
  * **確定する前に確認**。 AIで生成された回答は不正確である可能性があるため、レコードを確定する前に、常にカードの&#x200B;**ソース**&#x200B;を確認し、リンクされたソースと確認してください。
  * **実際のレコードでAI カードを組み合わせる**。 実際のレコードをアイデア創出スペースにドラッグ&amp;ドロップできます。

## オーディエンスとユースケース

アイデア創出スペースは、キャンペーン戦略の策定とキャンペーンブリーフの作成を担当する、製品マーケターやブランドマーケター向けに設計されています。

<!--
Too much: 

| Role | Primary job to be done |
|---|---|
| Brand Marketer | Identify messaging, trends, and cultural shifts that resonate with target audiences |
| Product Marketer | Launch insight-driven, culturally relevant campaigns that deliver business impact |
| Collaborators | Internal creative studios, external agencies, media planners/managers, and executives who need visibility into strategic direction |
-->

ワークスペース管理者は、次の手順に従って、アイデア創出スペースを使用してWorkfront Planningでレコードを作成できます。

* レコードの作成または編集を開始する際に、Planningからアイデア創出スペースでブリーフを作成します。
* AI プロンプトを使用して、システム内またはweb上の他のレコードから詳細を収集し、アイデア創出の概要を作成できます。
* ブリーフからプランニングレコードタイプを作成します。
* アイデア創出の概要を改善し、Planningの既存のレコードタイプを更新できます。

アイデア出しスペースの使用例を次に示します。

* **過去のパフォーマンスを使用して以前のキャンペーンを更新する**

  * 例えば、新しい四半期、シーズン、または製品のモーメントの既存のキャンペーンを更新できます。
  * これにより、過去の実績に基づいて、何が残るのか、何が変化するのか、そしてその理由を説明した「デルタブリーフ」を作成します。

* **過去のパフォーマンスを使用して最新のキャンペーンを作成**

  * 例えば、キャンペーン履歴を直接示すことなく、新しい製品、セグメント、イニシアチブを立ち上げる際にキャンペーンを作成できます。
  * これにより、ガイド付きのアイデア出し、推奨されるチャネルミックス、初期のコンセプトやメッセージの方向性を通じて、まったく新しいブリーフを作成できます。

## アイデア創出スペースで生成されたオブジェクト

アイデア創出スペースを使用してブレインストーミングをおこない、アイデアを立案することで、後でワークフローにとって重要なアイテムに変換できます。

アイデア創出スペースでは、社内または社外（web）のソースからあらゆるアイデアと情報を取り込み、ブリーフを作成します。 概要が完了したと判断したら、次のファイルまたはオブジェクトに書き出すことができます。

* PDF、Word、PowerPoint、Powerpointの各ファイル形式の1つ
* 計画レコード

  概要を計画レコードに書き出すことができるのは、Workfront Planningからアイデア創出スペースにアクセスしたときか、以前に計画レコードをアイデア創出レコードに接続したときだけです。

<!--
**************** CONSIDER INCLUDING THIS INFORMATION FROM JESH BARLOW ABOUT COWORKER IN CATALYZE?? - https://adobecorpdev.slack.com/archives/C091C0Y735W/p1788917610365089?thread_ts=1788917251.550099&cid=C091C0Y735W

Catalyze Coworker needs — panel inside Catalyze, not a rail from Unified ShellWhy this matters. Catalyze is AI-first. You can't use it without a prompt, so the prompting surface can't be something you open and close from Unified Shell. Coworker's rail was built to bolt onto apps that already work fine without AI. We need the opposite.

What we need

* Coworker embedded as a panel inside Catalyze (the Photoshop/Illustrator model), always present, minimized or expanded, never fully closeable.
* Not the Unified Shell rail that slides in, pushes the app, and only opens and closes from the shell.
* Quick terminology flag, since Coworker inverts it. By "panel" we mean embedded in the app. Their team uses "panel" for the shell version, so we have to be explicit every time.


Must-haves

* Minimized and expanded prompt bar states that live inside Catalyze, not tied to the shell.
* Minimize, never close. There's no state where the prompt disappears.
* Full UI control over how the prompt behaves.
* Headless Coworker so the panel can always sit on the canvas.


Where it stands (Aug 20 Shell/Catalyze sync with Stephen Gould)

* Headless is technically possible. Coworker can be hosted in Catalyze's own front-end.
* But Horia's team has no capacity to build or own an in-app rail. Deeper embedding means Catalyze eng builds the panel and owns it going forward.
* The open question is ownership, one-time integration vs owning the panel long-term. Still unresolved, and it's the thing that decides this.


Worth noting

* Experience Workspace and Brand Visibility (AM) already run Coworker without the shell, so headless isn't net-new. Let's learn how they did it before anyone calls it infeasible.
* Next step everyone agreed on is getting clarity from Horia's team and Joshua on rail ownership.

*************************************
-->

<!--
## Additional resources

* [Adobe Workfront Campaign Planning](https://business.adobe.com/jp/products/workfront/campaign-planning.html)
* [Adobe Workfront Planning documentation](/help/quicksilver/planning/planning-information.md)
* [Adobe GenStudio Overview](https://business.adobe.com/jp/products/genstudio.html)
* [Adobe Customer Journey Analytics](https://business.adobe.com/jp/products/adobe-analytics/customer-journey-analytics.html)

-->

<!--

Not sure if we should disclose this: 

## The problem the Ideation space solves

Before the Ideation space, campaign strategy relied on two slow, manual processes:

- **Gathering insights** — fragmented, time-consuming, and difficult when no prior audience data exists
- **Aligning stakeholders** — without a shared, data-backed "hook," executives, creatives, and channel partners often work from different assumptions, causing rework and delays

The Ideation space automates insight synthesis and generates a structured brief that gives everyone a shared starting point.
-->

<!--
## What's included, phase by phase

| Phase | Timeline | What's included |
|---|---|---|
| Closed Beta | July 2026 | Limited customers/users/campaigns; core agent skills (strategy framing, messaging ideation, audience definition, data ingestion, brief generation); CJA data integration |
| Open Beta | ~Sept 2026 (planned) | Quality/performance improvements; CJA integration refinements; Workfront Planning handoff; data visualization; Planning workspace structure ingestion; Unity/Conversational UI integration |
| General Availability | H2 2026 (planned) | Bring Your Own Data Source (BYODS); Workfront/Workfront Planning data integration; audience data integration; social data integration; workflow ingestion; strategy testing capabilities |

At GA, the Ideation space is also expected to be accessible through the GenStudio Home conversational UI, running as part of Adobe's Agent Orchestrator suite of agents.
-->