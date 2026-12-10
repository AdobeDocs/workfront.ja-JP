---
title: AI を活用したフォーム入力で、プロンプトやドキュメントを使用してリクエストを入力
content-type: reference
description: AIを活用して、プロンプトを入力したりドキュメントを指定したりすることで、リクエストフィールドを自動入力することができます。
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 7%
---
# AI を活用したフォーム入力で、プロンプトやドキュメントを使用してリクエストを入力

>[!IMPORTANT]
>
>この機能を使用するには、Workfront AI アシスタントを使用するための要件を満たしている必要があります。 詳しくは、[AI アシスタントの前提条件](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)を参照してください。
>
>2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。
>
>Coworkerは現在、ヘルスケア、金融、その他の機密データを扱う業界の組織には利用できません。
>
>CX ENTERPRISE COWORKERのローンチ前にAI契約に同意した企業は、AI アシスタントを利用できます。
>
>AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。
>
>共同作業者について詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。

AIを活用して、入力したプロンプトに基づいてリクエストフィールドを自動入力できます。 また、プロンプトに追加した次の情報に基づいてフィールドを入力することもできます。

* メール
* アップロードされたドキュメント
* プロジェクト、タスク、イシューへのリンク。

リクエストを送信する前に、これらの提案を承認または却下できます。

この機能は、WorkfrontとWorkfront Planningの両方のリクエストについて、Workfront リクエスト領域でリクエストを作成する際に使用できます。

## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe WorkfrontまたはWorkflow パッケージ</td> 
   <td> <p>任意 </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront プラン</td> 
   <td> <p>コントリビューター以上</p>
   <p>リクエスト以上</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">アクセスレベル設定</td> 
   <td> <p>イシューへのアクセス権を編集</p>  </td> 
  </tr> 
   <td role="rowheader">オブジェクト権限</td> 
   <td><p>リクエストキューにリクエストを追加するためのアクセス権</p> <p>既存のリクエストに対する表示またはそれ以上の権限</p> <p>リクエストキューの設定について詳しくは、<a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">リクエストキューの作成</a>を参照してください。 </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

詳しくは、[Workfront ドキュメントのアクセス要件](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)を参照してください。

+++

## 前提条件

AIを活用したフォーム入力を使用して、プロンプトまたはドキュメントを使用してリクエストを入力するには、次のうち&#x200B;**すべてを**&#x200B;適用する必要があります。

* 組織には、Select、Prime、Ultimate WorkfrontまたはWorkflow パッケージが必要です
* 2026年9月にCX Coworkerを起動する前に、次の設定を有効にする必要があります。 以下の設定は使用できなくなりました。 自社で有効にする場合は、Workfrontの担当者にお問い合わせください。
  * Workfront管理者がAdobe Gen AI契約書に署名している必要があります

    契約書への署名について詳しくは、[Adobe Gen AI契約書への署名](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md)を参照してください。
  * Workfront管理者が、組織のシステム設定でAI アシスタントを有効にしている必要があります

    システム設定でAI アシスタントを有効にする方法について詳しくは、[AI アシスタントを有効または無効にする](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)を参照してください。

## AIによるフォーム入力を使用する際の考慮事項

AIを活用したフォーム入力を使用する場合は、次の点を考慮してください

* AI フォーム入力では、既に入力したフィールドは上書きされません。
* ユーザーは、他の方法ではアクセスできないデータの提案を受け取りません。
* 計算データに依存するフィールドはサポートされていません。 例えば、フィールド Aが計算フィールドで、フィールド Bのオプションがフィールド Aから派生している場合、フォーム入力はフィールド Bに自動的に入力できません。

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## AI （人工知能）を活用したフォーム入力の実現

>[!NOTE]
>
>AIによるフォーム入力は組織レベルで有効になっており、特定のユーザーまたはアクセスレベルに対して有効または無効にすることはできません。

詳しくは、[&#x200B; システム環境設定の設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)を参照してください。

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## テキストプロンプトから提案を取得

AIを利用して、フォームに入力した電子メールなどのテキストをもとにフィールド値を提案できます。 テキストブロックにペーストすると、Workfrontはテキストを処理して、テキストに基づいてフィールド値を提案します。

例えば、電子メールに「これは6月1日が期限です」と記載されており、リクエストフォームに期日のフィールドがある場合、AI フォーム入力は、そのフィールド値に6月1日を提案します。

Workfrontでは、フォームに入力する際に、同様のコンテキストに関する以前のリクエストも確認します。 例えば、プロンプトが特定のクライアントのリクエストであることを示した場合、Workfrontは以前のリクエストに基づいて、そのクライアントの請求先住所を自動的に検索して入力できます。

テキストでペーストして、フォーム全体またはフォームの単一のセクションに適用できます。

貼り付けたテキストプロンプトに基づいて提案を使用するには：

1. リクエストの作成を開始します。

   手順については、[&#x200B; リクエストの作成と送信](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)を参照してください。

1. テキストプロンプトをフォーム全体に適用するには、フォーム名の下にあるAI アイコン ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

   または

   1つのセクションにテキストプロンプトを適用するには、セクション名の横にあるAI アイコン ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

1. プロンプトボックスにテキストをペーストします。
1. 「**フォームに入力**」をクリックします。

   Workfrontは、フォームの候補を生成します。
1. フィールドの候補ごとに、そのフィールドの&#x200B;**承諾**&#x200B;または&#x200B;**却下**&#x200B;を選択します。

   ![提案の承認または拒否](assets/accept-reject-suggestion.png)

   または

   Select **すべての提案を受け入れる**&#x200B;または&#x200B;**すべての提案を受け入れる**&#x200B;または拒否する。

   >[!NOTE]
   >
   >レビューされていない提案は、リクエストを送信すると自動的に承認されます。
1. 「**送信**」をクリックしてリクエストを送信します。

### テキストプロンプトの例

これらの例では、AIが他のプロジェクトを参照できるさまざまな方法のプロンプトを示しています。

#### 過去の顧客キャンペーンの参照

>[!BEGINSHADEBOX]

（顧客企業）の第2四半期のローンチと同様のキャンペーンリクエストを作成しますが、今回は自動車部門です。 同じ成果物セットとオーディエンスプロファイルを使用します。

>[!ENDSHADEBOX]

#### 既存プロジェクトの基盤

>[!BEGINSHADEBOX]

昨年の春の（プロジェクト名）プロジェクトのキックオフと同じ設定を使用します。 同じ経営陣のオーディエンスを対象に、今四半期の日付を更新したデジタル広告キャンペーンを実施したいと考えています。

>[!ENDSHADEBOX]

#### 過去の成果物のスタイルの再利用

>[!BEGINSHADEBOX]

昨年実施した（顧客企業）夏のプロモーションキャンペーンと同様のリクエストを準備します。 ソーシャルメディアアセットに重点を置き、スペイン語を主要言語として据え、予算を75,000 ドルに調整しましょう。

>[!ENDSHADEBOX]

#### 従来のキャンペーンタイプでの拡張

>[!BEGINSHADEBOX]

第1四半期の（キャンペーン名）ウェビナーシリーズキャンペーンを参考にしてください。 同じような登録ワークフローとアセットが欲しいのですが、今回は「財務計画におけるAI」というトピックで、聴衆は若い専門家です。

>[!ENDSHADEBOX]

#### 異なる製品に対するリクエストの繰り返し

>[!BEGINSHADEBOX]

私たちが取り扱った（顧客企業）リブランディングプロジェクトと同様にキャンペーンリクエストを設定しますが、（新しい顧客企業）をクライアントとして置き換えます。 企業ブランドに即した成果物を作成。

>[!ENDSHADEBOX]

#### 暗黙的な参照を含むナラティブスタイル

>[!BEGINSHADEBOX]

昨年のホリデーソーシャル広告と同様のキャンペーンを計画しています。 予算は約5万、目標はリードジェネレーション、成果物はInstagramとTikTokのアセットを含める必要があります。

>[!ENDSHADEBOX]


## アップロードしたドキュメントに基づいた提案を取得

AIを活用したフォーム入力では、プロンプトを使用してリクエストに入力したり、アップロードしたドキュメントにもとづいてフィールド値を提案したりできます。

このタイプの提案では、同様のコンテキストに対する以前のリクエストもチェックします。 例えば、プロンプトが特定のクライアントのリクエストであることを示した場合、Workfrontは以前のリクエストに基づいて、そのクライアントの請求先住所を自動的に検索して入力できます。

### ドキュメントのアップロードガードレール

#### サポートされているファイルタイプ

次のファイルタイプがサポートされています。

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### サポートされるファイルサイズ

各ファイルのサイズは最大100 MBです

#### ファイル数

最大50個のファイル（ページ、スライド、シート）をアップロードできます。

>[!IMPORTANT]
>
>文書は一連の画像に変換され、それぞれが別のファイルと見なされます。
>
>例えば、50枚のスライドを含む1つのPowerPointをアップロードしたり、各スライドに10 ページが含まれる5つのWord文書をアップロードしたりできます。

#### サポートされているフィールドタイプ

Workfrontのフィールドタイプは、特定のフィールドを自動入力できるかどうかに影響します。

<table>
<tr>
<td>AIによる<b> サポートされている</b><br> フォームの入力は入力可能です</td>
<td>AIによる<b> サポートされていません</b> <br> フォーム入力が入力されません</td>
</tr>
<tr>
<td>
<ul>
<li>1 行テキスト</li>
<li>テキスト領域または段落</li>
<li>日付フィールド</li>
<li>チェックボックス</li>
<li>ラジオボタン</li>
<li>シングルおよびマルチSelectのドロップダウン</li>
<li>外部ルックアップ</li>
<li>内部ルックアップ</li>
<li>リファレンス</li>
<li>Workfront Planningの埋め込みフィールド</li>
</ul>
</td>
<td><li>先行入力</li>
</ul>
</td>
</tr>
</table>

#### その他のベストプラクティス

AI フォーム入力にドキュメントをアップロードする際には、次の点を考慮してください。

* AI フォーム入力は現在、ラテン文字のアルファベット用に最適化されています。
* 8 ポイント以上のテキストサイズを使用することをお勧めします。
* AI フォームの入力は、回転または歪んだ画像、グラフ、画像内のオブジェクトのカウントや空間的な理由の使用など、文書内の画像に問題がある場合があります。
* いつものように、リクエストを送信する前に結果を確認することをお勧めします。

### 文書をアップロードしてリクエストを自動入力

ドキュメントをアップロードして、フォーム全体またはフォームの単一のセクションに適用できます。

1. リクエストの作成を開始します。

   手順については、[&#x200B; リクエストの作成と送信](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)を参照してください。

1. ドキュメントをフォーム全体に適用するには、フォーム名の下にあるAI アイコン ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

   または

   1つのセクションのドキュメントを適用するには、セクション名の横にあるAI アイコン ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

1. 「**ファイルをアップロード**」をクリックし、ファイルマネージャーからファイルを選択します。

   または

   ファイルマネージャーから「**ファイルをアップロードしてリクエストフォームを自動入力**」ボックスにドキュメントをドラッグします。
1. 「**フォームに入力**」または「**セクションに入力**」をクリックします。

   Workfrontは、フォームの候補を生成します。
1. フィールドの候補ごとに、そのフィールドの&#x200B;**承諾**&#x200B;または&#x200B;**却下**&#x200B;を選択します。

   ![提案の承認または拒否](assets/accept-reject-suggestion.png)

   または

   Select **すべての提案を受け入れる**&#x200B;または&#x200B;**すべての提案を受け入れる**&#x200B;または拒否する。

   >[!NOTE]
   >
   >レビューされていない提案は、リクエストを送信すると自動的に承認されます。
1. 「**送信**」をクリックしてリクエストを送信します。

### 別のオブジェクトへのリンクを追加して、リクエストを自動入力する

既存のプロジェクト、タスク、イシューへのリンクをプロンプトに追加して、フォーム全体またはフォームの単一のセクションに適用できます。

1. 新しいリクエストに含める情報が必要なプロジェクト、タスク、またはイシューに移動し、オブジェクトのリンクをブラウザーのアドレス行からクリップボードにコピーします。

   プロジェクト、タスク、イシューは、リクエストと同じWorkfront インスタンスに存在する必要があります。

1. リクエストの作成を開始します。

   手順については、[&#x200B; リクエストの作成と送信](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)を参照してください。

1. リンクされたオブジェクトの情報をフォーム全体に適用するには、フォーム名の下にある&#x200B;**AI アイコン** ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

   または

   1つのセクションに対してリンクされたオブジェクトから情報を適用するには、セクション名の横にある&#x200B;**AI アイコン** ![AI アイコン &#x200B;](assets/request-prompt-icon.png)をクリックします。

1. プロンプトを追加し、プロジェクト、タスク、またはイシューからコピーしたリンクをプロンプトウィンドウに貼り付けます。
1. （条件付き）「**フォームに適用**」または「**セクションに適用**」をクリックします。
1. 「**フォームに入力**」または「**セクションに入力**」をクリックします。

   Workfrontは、フォームの候補を生成します。
1. 各フィールドの提案について、そのフィールドの&#x200B;**提案を承認**&#x200B;または&#x200B;**提案を拒否** アイコンをクリックします。

   ![提案の承認または拒否](assets/accept-reject-suggestion.png)

   または

   Select **すべての提案を受け入れる**&#x200B;または&#x200B;**すべての提案を受け入れる**&#x200B;または拒否する。

   >[!NOTE]
   >
   >レビューされていない提案は、リクエストを送信すると自動的に承認されます。
1. 「**送信**」をクリックしてリクエストを送信します。

## トラブルシューティング

予想される提案が得られない場合は、次のいずれかの原因が考えられます。

* 以前のリクエストのフィールド値を提案する前に、システムに少なくとも1か月のリクエストデータが必要です。
* ドキュメントをアップロードする際に、ドキュメントのアップロードガードレールに従っていない可能性があります。 詳しくは、この記事の「[&#x200B; ドキュメントのアップロードガードレール &#x200B;](#document-upload-guardrails)」を参照してください。
* AI フォーム入力では、外部参照フィールド値を入力できます。 ただし、外部参照フィールドが数式フィールドに依存している場合、AIはフィールドオプションを正確に取得できず、フィールド値を入力しません。


