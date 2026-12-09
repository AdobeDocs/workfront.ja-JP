---
product-area: workfront-basics
navigation-topic: workfront-mcp-server
title: 直接インストールに使用できるスキル
description: Workfrontには、LLMに直接インストールできるスキルがいくつかあります。
author: Becky
feature: Get Started with Workfront
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '290'
ht-degree: 1%
---

# 直接インストールに使用できるスキル

Adobe Workfrontには、LLMに直接インストールできるスキルがいくつかあります。 適切なステップが既に組み込まれているため、これらのツールを特定のタスクにどのように使用するかをスキルがガイドします。

これらのスキルは、Adobe Skills GitHub リポジトリのファイルとして見つけることができます。 このリポジトリには、様々なAdobe製品のファイルが含まれています。 これらのファイルをダウンロードしてClaudeにコピーすると、Claudeはファイルに記載されているスキルを使用できます。

たとえば、プランニングソリューションアーキテクトスキルでは、ClaudeはWorkfrontプランニングに関する質問に答え、いくつかのアクションを実行できます。

これらのスキルをLLMにコピーした後に呼び出したり、トリガーしたりする必要はありません。 代わりに、自然言語で質問することで、通常どおりLLMと対話できます。LLMでは、会話に適したスキルに記載されている情報とアクションを使用します。

>[!NOTE]
>
>現在、これらのスキルはClaudeでのみ利用可能です。
>ClaudeをAdobeで設定する方法については、Adobe Developer ドキュメントの[はじめに](https://developer.adobe.com/adobe-for-creativity/getting-started/)を参照してください。

## Workfront GitHub リポジトリからClaudeにスキルをインストールする

1. GitHubの[Adobe Workfront スキルリポジトリ &#x200B;](https://github.com/adobe/skills/tree/main/plugins/workfront)に移動します。
1. 使用するスキルフォルダーをダウンロードします。
1. フォルダーをClaude スキルライブラリにコピーします。

   * Claude Desktop: `~/Library/Application Support/Claude/skills/` （macOS）または同等の製品。
   * クロードコード：`~/.claude/skills/`。

<!--

1. Go to the [Adobe Workfront skills repository](https://github.com/adobe/skills/tree/main/plugins/workfront) on GitHub.
1. Download the skill file you want to use.
1. In Claude, click **Customize**.
1. Select **Skills**.
1. Click **Create skill** -> **Upload a skill**.
1. Upload the zipped skill file to Claude, then click **Confirm** to install.

-->

## 現在利用可能なスキル

| スキル / フォルダーへのリンク | スキルの説明 | 次の用途で使用可能 |
|---|---|---|
| [&#x200B; プランニング ソリューション アーキテクト &#x200B;](https://github.com/adobe/skills/tree/main/plugins/workfront/skills/wf-planning-solution-architect) | Workfront Planning Workspaceをニーズに合わせて構成し、Workfront Planningに関する質問に答えます。 | Claude |
