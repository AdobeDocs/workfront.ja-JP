---
title: WorkfrontでのCX Enterprise Coworkerの使用
content-type: reference
description: WorkfrontでのCX Enterprise Coworkerの使用方法を説明します。
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 24dc4011a3326821fde5dc955cdf13da46b0d2b8
workflow-type: tm+mt
source-wordcount: '587'
ht-degree: 6%
---
# WorkfrontでのCX Enterprise Coworkerの使用

<div class="preview">このページで強調表示されている情報は、まだ一般に利用できない機能を指します。 すべてのユーザーのプレビュー環境でのみ使用できます。</div>

Workfront内からCX Enterprise Coworkerにアクセスできます。

WorkfrontでCoworkerを使用する場合、次のような情報とオブジェクトを操作できます。

* WorkfrontまたはWorkfront Planningにあります。
* に対する権限があります。

Coworkerは大規模なAdobe CX Enterprise エコシステムの一部であるため、Coworkerを使用して他のAdobe製品の情報やオブジェクトを操作できます。これは、Workfrontの右側のパネルで行うことも、WorkfrontからAdobe Coworkerのインターフェイスに移動することもできます。

Workfront以外でのCoworkerとその機能について詳しくは、[Adobe CX Enterprise Coworker チャットの概要](https://experienceleague.adobe.com/ja/docs/coworker/content/chat/overview)を参照してください。


## アクセス要件

+++ 展開すると、この記事の機能のアクセス要件が表示されます。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront パッケージ</td> 
   <td> <p>任意</p> </td> 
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

* Coworkerで操作する前に、Workfront オブジェクトに対する既存のアクセス権と権限が必要です。 例えば、Coworkerでプロジェクトに関する情報を表示するには、少なくともプロジェクトへの表示アクセス権が必要です。
* Workfrontで変更を加えるには、組織のシステム環境設定で「MCP ツールを書き込む」オプションを有効にする必要があります。 デフォルトでは、Coworkerには読み取り専用の機能があります。

  詳細と手順については、[&#x200B; システム環境設定の設定](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)を参照してください。


## Workfrontでの共同作業の使用

1. 次のいずれかの操作を行います。

   * Workfront ページの上部で、同僚アイコン ![同僚アイコン &#x200B;](assets/coworker-icon.png)をクリックします。
   * <span class="preview"> ホームページで、ページの上部にある「**同僚に質問**」ボックスに質問またはプロンプトを入力するか、提案されたプロンプトをクリックします。 詳しくは、[&#x200B; ホームから同僚に質問](/help/quicksilver/workfront-basics/using-home/using-the-home-area/get-started-with-home.md#coworker-prompt-box)を参照してください。</span>

1. （条件付き）同僚アイコンをクリックした場合は、画面の右側のパネルに質問またはプロンプトを入力します。

1. Coworkerが必要な回答を提供しない場合は、プロンプトを調整して、もう一度試してください。

   プロンプトの例については、[Adobe Workfront MCP サーバーの使用](/help/quicksilver/ai-in-workfront/workfront-mcp-server/use-workfront-mcp-server.md)の記事のプロンプトを参照してください。
1. チャット入力ボックスのアクションのいずれかを使用します。

   * **+ （添付）**：次の機能の添付メニューを開きます。
     * コマンド
     * ファイルを添付
     * オブジェクトの参照
   * **プランモード**：共同作業者チャットにステップバイステップのプランを提案するよう依頼し、承認のために一時停止してから実行します。 これをオフにすると、同僚チャットが直接動作します。
   * **文字起こしビュー**:Coworker Chatの内部アクティビティ（標準、フォーカス、詳細）の表示量を制御します。
   * **マイク**：音声入力でメッセージを指示します。 Selectが再びレコーディングを停止。
   * **送信**: メッセージを送信します。 同僚のチャットが応答している間、これは割り込みに使用できる停止制御になります。

   これらのアクションについて詳しくは、[Adobe CX Enterprise Coworker ドキュメントのチャット入力ボックス &#x200B;](https://experienceleague.adobe.com/ja/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#the-chat-input-box)を参照してください。

1. 以前のチャットを表示および管理するには、同僚パネルのチャットアイコン ![&#x200B; チャットアイコン &#x200B;](assets/ai-icon.png)をクリックします。

   チャットについて詳しくは、Adobe CX Enterprise Coworker ドキュメントの[&#x200B; チャットの管理](https://experienceleague.adobe.com/ja/docs/cx-enterprise-ai/experience-cloud-ai/coworker/chat/ui-guide#manage-your-chats)を参照してください。
1. 同僚パネルを展開するには、展開アイコン ![展開アイコン &#x200B;](assets/coworker-expand-icon.png)をクリックします。
1. Adobe CX Enterprise Coworker インターフェイスに移動するには、ページの右上隅にあるアプリアイコン ![&#x200B; アプリアイコン &#x200B;](assets/apps-icon.png)をクリックし、使用可能なアプリケーションのリストから「同僚」を選択します。

