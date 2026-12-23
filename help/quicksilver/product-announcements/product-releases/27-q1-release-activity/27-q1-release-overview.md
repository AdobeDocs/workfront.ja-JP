---
title: 2027年第1四半期リリースの概要
description: このページでは、2027年第1四半期リリースに含まれる機能に関する情報を提供します。 これらの機能強化は、その四半期を通じて本番動環境で利用できるようになる予定です。
author: Courtney
draft: Probably
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 24dc4011a3326821fde5dc955cdf13da46b0d2b8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 9%
---

# 2027年第1四半期リリースの概要

このページでは、2027年1月に予定されている2027年第1四半期リリースに含まれる機能に関する情報を提供します。

このページの機能強化は、プレビュー環境で利用できます。 このページは、2027年第1四半期のリリースが予定されている実稼動リリースに近づいたときに、さらに機能強化を加えて更新されます。

>[!IMPORTANT]
>
>
>月次リリースと四半期リリースは、特に指定がない限り、毎月第 2 週の木曜日に公開される予定です。
>
>| 毎月のリリース | 四半期リリース |
>|----|----|
>| <ul><li>2026.11 （2026年11月12日（PT））</li><li>2026.12 （2026年12月17日（PT））</li><li>2027.01 （2027年1月21日（PT））</li></ul> | <ul><li>2027.01 （2027年1月21日（PT））</li></ul> |
>
>迅速リリースプロセスについて詳しくは、[迅速リリースプロセスを有効化または無効化](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)を参照してください。
>
>このスケジュールに従わない機能には、次のいずれかのバッジが表示されます。
>
>* [!BADGE 同時リリース]{type=Neutral}
>   これらの機能は、機能の一部である他のAdobe製品のリリーススケジュールなどの技術的な状況により、プレビュー環境と実稼動環境で同時にリリースされます。
>* [!BADGE &#x200B; オフスケジュール]{type=Neutral}
>   これらの機能は、標準のWorkfront リリーススケジュール外でリリースされます。

## Adobe Workfront の機能強化

* [管理者機能の強化](#administrator-enhancements)
* [アジャイルの機能強化](#agile-enhancements)
* [AIの機能強化](#ai-enhancements)
* [ドキュメントの機能強化](#documents-enhancements)
* [財務管理の機能強化](#financial-management-enhancements)
* [プロジェクトの機能強化](#project-enhancements)
* [レポートの機能強化](#reporting-enhancements)
* [機能強化の要求](#requesting-enhancements)
* [その他の機能強化](#other-enhancements)

### 管理者機能の強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#new-system-preference-to-apply-advanced-display-logic-in-bulk-edits">一括編集で高度な表示ロジックを適用するための新しいシステム環境設定</a></p>
                <p>[!BADGE Workflow Prime以降]{type=Informative}</p>
                <p>システム環境設定の新しい設定を使用して、オブジェクトを一括編集する際に高度な表示ロジックが機能するかどうかを設定できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#convert-basic-display-logic-to-advanced-display-logic">基本表示ロジックを高度な表示ロジックに変換</a></p>
                <p>[!BADGE Workflow Prime以降]{type=Informative}</p>
                <p>「詳細ロジック」オプションをオンにすると、既存の基本表示ロジックが自動的に高度な表示ロジック式に変換されます。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#add-custom-applications-as-pinned-pages-in-layout-templates">レイアウトテンプレートでカスタムアプリケーションをピン留めしたページとして追加する</a></p>
                <p>管理者は、カスタムアプリケーションをレイアウトテンプレートのピン留めページとして追加できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
<!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#control-mcp-tools-access-by-access-level">Control MCP tools access by access level</a></p>
                <p>You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#share-companies">Share companies</a></p>
                <p>You can now share companies the same way you share other objects such as projects and tasks.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#custom-quarters-changes">カスタム四半期の変更</a></p>
                <p>設定の「カスタム四半期」領域の名前が「日付」および「イベント」に変更され、プランニング・パッケージを持つ顧客に対する新しいセクションが追加されました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#formula-constants">数式の定数</a></p>
                <p>管理者は、計算フィールドで参照できる、グローバルに定義された再利用可能な式を作成できるようになりました。</p>
            </td>
            <td><p>2026年12月2日（PT）</p></td>
            <td><p>未定</p></td>
            <td><p>未定</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#interface-update-for-timesheet-profiles-and-hour-types-lists">タイムシート プロファイルと時間タイプ リストのインターフェイスの更新</a></p>
                <p>[!BADGE Off schedule]{type=Neutral}</p>
                <p>設定のタイムシート プロファイルと時間タイプ リストのルック&amp;フィールが更新され、強化リストになりました。</p>
            </td>
            <td><p>2026年11月19日（PT）</p></td>
            <td><p>2026年11月19日（PT）</p></td>
            <td><p>2026年11月19日（PT）</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#environment-promotion-available-for-workfront-planning">Workfront計画で利用可能な環境プロモーション</a></p>
                <p>[!BADGE Off schedule]{type=Neutral}</p>
                <p>Workfront管理者は、ある環境から別の環境にWorkfront Planning ワークスペースとそのオブジェクトを昇格できるようになりました。</p>
            </td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#permissions-for-removing-an-attached-custom-form">添付されたカスタムフォームを削除するための権限</a></p>
                <p>カスタムフォームを共有する際に、管理アクセス権を持つユーザーに対して、フォームが添付されているオブジェクトからフォームを削除する権限を設定できるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#mark-a-custom-field-as-a-featured-field">カスタムフィールドを特集フィールドとしてマーク</a></p>
                <p>フィルター、ビュー、グループ化を作成する際や、フォームデザイナーのフィールドライブラリで、カスタムフィールドを注目項目としてマークして、使用可能なフィールドの上部に表示できるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#values-verified-on-custom-fields-when-changing-the-format">形式を変更する際にカスタムフィールドで検証された値</a></p>
                <p>既存のテキストカスタムフィールド形式を数値または通貨に変更すると、システムが互換性のない値をチェックするようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-admin-and-setup.md#change-history-now-tracks-canvas-dashboard-objects">変更履歴がCanvas ダッシュボードオブジェクトを追跡するようになりました</a></p>
                <p>[!BADGE Off schedule]{type=Neutral}</p>
                <p>変更履歴では、Canvas ダッシュボードまたはレポートを作成、更新、または削除したユーザー、いつから、何が変更されたかを記録できるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年10月29日（PT）</p></td>
        </tr>
    </tbody>
</table>

### アジャイルの機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-agile.md#updated-look-and-feel-for-editing-fields-on-agile-cards">アジャイルカードのフィールドを編集するためのルックアンドフィールを更新しました</a></p>
                <p>アジャイルカードの編集に使用するフィールドのルックアンドフィールが、Workfrontの他のスタイルに合わせて更新されました。</p>
            </td>
            <td><p>2026年11月19日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### AIの機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#ask-coworker-from-the-top-of-home">ホームの上から同僚に質問</a></p>
                <p>ホーム ページの上部にCoworker プロンプトボックスが表示され、サイドパネルでCoworkerが開くようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#new-add-collaborator-page-for-ai-collaborators">AI共同作業者の新しい「共同作業者を追加」ページ</a></p>
                <p>AI共同作業者を追加すると、新しい「共同作業者を追加」ページは、カスタム、Adobe ネイティブ、すぐに使用できる共同作業者を整理し、トリガーエリアを追加します。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#new-ready-to-use-prebuilt-ai-collaborators">すぐに使用できる新しい事前定義済みのAI コラボレーター</a></p>
                <p>コラボレーターの追加ページから、メタデータマネージャー、実稼動スペシャリスト、バージョン比較、およびコンテキストサマライザー事前構築済みAI コラボレーターをオンにできるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#planning-calendars-and-timeline-events-now-available-through-the-workfront-mcp-server">プランニングカレンダーとタイムラインイベントが、Workfront MCP サーバーから利用できるようになりました</a></p>
                <p>Workfront MCP サーバーのプランニングカレンダーツールを使用して、Workfront プランニングカレンダー、休日、カスタムイベントを作成および管理できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#configure-the-request-reviewer-prebuilt-ai-collaborator">審査担当者を依頼する事前構築済みのAI Collaboratorの設定</a></p>
                <p>[!BADGE Concurrent release]{type=Neutral}</p>
                <p>管理者は、事前に構築されたAI共同作業者であるリクエストレビュアーを作業エージェントとして設定し、情報が欠落したり、一貫性がなかったりする問題をチェックできるようになりました。</p>
            </td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
        </tr>
        <!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#unified-approvals-now-available-in-coworker">Unified approvals now available in Coworker</a></p>
                <p>[!BADGE Concurrent release]{type=Neutral}</p>
                <p>You can now use Coworker to make approval decisions, create and update grouped approvals, and get real-time browser updates for approvals.</p>
            </td>
            <td><p>December 17, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>December 17, 2026</p></td>
        </tr>
        -->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#use-writer-playbooks-to-create-work-agents">ライターのプレイブックを使用した作業エージェントの作成</a></p>
                <p>[!BADGE Concurrent release]{type=Neutral}</p>
                <p>Writer Playbooksを使用して作業エージェントを作成できるようになりました。</p>
            </td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#work-agents-adobe-native-support">Work Agents:Adobe ネイティブサポート</a></p>
                <p>[!BADGE Concurrent release]{type=Neutral}</p>
                <p>外部プラットフォームを設定したり、外部の資格情報を入力したりすることなく、Adobe CX Enterprise Coworkerを使用して作業リクエストを処理するCX Enterprise Coworker共同作業者を使用する作業エージェントを作成できるようになりました。</p>
            </td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-ai.md#some-icons-removed-from-adobe-cx-enterprise-coworker-in-workfront">WorkfrontのAdobe CX Enterprise Coworkerから削除された一部のアイコン</a></p>
                <p>WorkfrontのAdobe CX Enterprise Coworkerを簡略化するために、「設定」アイコンと「成果物」アイコンが削除されました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### ドキュメントの機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#delegate-unified-document-approvals">統合ドキュメント承認の委任</a></p>
                <p>統合ドキュメントの承認を別のユーザーに委任し、レビューを承認、却下、または完了としてマークできるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#assess-workfront-fusion-scenarios-for-adobe-cloud-storage-and-unified-review-and-approval">Adobeのクラウドストレージと統一されたレビューと承認に関するWorkfront Fusionのシナリオを評価</a></p>
                <p>Adobe クラウドストレージと統一されたレビューと承認をサポートするバージョンのWorkfrontに移行する前に、Fusionの移行評価スキルを使用して、どのWorkfront Fusion シナリオで更新が必要かを確認できるようになりました。 </p>
                <p>重要：スキルは移行ツールであり、Workfrontやシナリオに変更はありません。</p>
            </td>
            <td><p>該当なし</p></td>
            <td><p>なし</p></td>
            <td><p>該当なし</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#new-features-in-adobe-cloud-drive-v120">Adobe Cloud Drive v1.2.0の新機能</a></p>
                <p>[!BADGE Concurrent release]{type=Neutral}</p>
                <p>[!BADGE Workflow Ultimate]{type=Informative}</p>
                <p>Adobe Cloud Drive v1.2.0では、直接アップロード、一時停止と再開の同期、バージョン履歴、ローカルストレージ管理、Sync Activity、およびOpen in Workfrontが導入されています。</p>
            </td>
            <td><p>2026年11月25日（PT）</p></td>
            <td><p>2026年11月25日（PT）</p></td>
            <td><p>2026年11月25日（PT）</p></td>
        </tr>
<!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#consistent-review-and-approval-buttons-across-documents">Consistent review and approval buttons across documents</a></p>
                <p>Review and approval buttons now look and work the same everywhere you review documents, and some buttons have new names.</p>
            </td>
            <td><p>November 5, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->     
<!--   
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#turn-the-approved-with-changes-decision-on-or-off">Turn the Approved with changes decision on or off</a></p>
                <p>System Administrators can now turn the "Approved with changes" decision on or off for document approvals.</p>
            </td>
            <td><p>November 5, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-documents.md#configure-unified-review-and-approval-email-notifications">統一されたレビューと承認のメール通知を設定</a></p>
                <p>これで、18件の統一されたレビューと承認のメール通知を設定できるようになりました。件名は少し変更されています。</p>
            </td>
            <td> <p>11月5日（PT）。</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### 財務管理の機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-financial-management-enhancements.md#date-effective-job-roles-for-users">ユーザーに対する有効な担当業務の日付</a></p>
                <p>期間ごとに異なる担当業務をユーザーに割り当てることができるようになりました。Workfrontでは、作業日にアクティブな担当業務を使用して財務情報を計算します。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
<!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-financial-management-enhancements.md#apply-markup-to-billable-expenses">Apply markup to billable expenses</a></p>
                <p>You can now apply markup to billable expenses, which is added to the planned and actual revenue of the project.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-financial-management-enhancements.md#deactivate-exchange-rates">為替レートを無効にする</a></p>
                <p>システム管理者は、為替レートのリストから通貨を非アクティブ化し、後で再びアクティブ化できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### プロジェクトの強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
<!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-projects.md#project-hierarchy-now-available">Project hierarchy now available</a></p>
                <p>The new Hierarchy area of a project, program, or portfolio shows a collapsible list of all associated projects, tasks, and issues.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-projects.md#associate-projects-with-a-parent-project">Associate projects with a parent project</a></p>
                <p>You can now group related projects under a parent project to create object hierarchies that represent the relationships between projects.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-projects.md#resolve-comment-threads">コメントスレッドを解決</a></p>
                <p>すべてのビューアのコメントストリームからコメントスレッドを非表示にするようにコメントスレッドを解決し、後で解決を解除して元に戻すことができるようになりました。</p>
            </td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-projects.md#unavailable-status-guidance">使用できないステータスガイダンス</a></p>
                <p>[!BADGE Off schedule]{type=Neutral}</p>
                <p>保存されたイシュー、タスク、またはプロジェクトのステータスが利用できない場合、その理由を警告で説明し、保存されたステータスコードが表示されるようになりました。</p>
            </td>
            <td><p>2026年11月4日（PT）</p></td>
            <td><p>2026年11月4日（PT）</p></td>
            <td><p>2026年11月4日（PT）</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-projects.md#pin-important-threads-to-the-top-of-updates">重要なスレッドを更新の先頭にピン留めする</a></p>
                <p>プロジェクト、タスク、イシュー、またはリクエストの更新領域の上部に最も重要なスレッドを固定して、チームに主要な情報を表示できるようにできるようになりました。</p>
            </td>
            <td><p>2026年10月15日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### レポートの機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#include-connected-planning-records-in-workfront-object-reports-in-canvas-dashboards">Canvas ダッシュボードのWorkfront オブジェクトレポートに、接続されたプランニングレコードを含める</a></p>
                <p>Workfront オブジェクトに接続されているプランニングレコードのデータをCanvas ダッシュボードレポートに含めることができるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#group-date-fields-by-time-segment-in-tables-and-drilldowns">テーブルとドリルダウンの時間セグメント別に日付フィールドをグループ化する</a></p>
                <p>テーブルまたはドリルダウンの日付フィールドでグループ化する場合、日、週、月、年など、グループ化する時間セグメントを選択できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#request-access-to-a-dashboard-you-cant-view">表示できないダッシュボードへのアクセスをリクエスト</a></p>
                <p>表示権限のないダッシュボードから直接アクセスをリクエストできるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#table-report-sort-preferences-in-canvas-dashboards">カンバスダッシュボードの表レポートの並べ替え環境設定</a></p>
                <p>レポート作成者は、Canvas ダッシュボードのテーブルレポートに最大3つのデフォルトのソートレベルを保存できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#filter-and-quick-search-planning-paragraph-fields-in-canvas-dashboards">フィルターとクイック検索キャンバスダッシュボードのプランニング段落フィールド</a></p>
                <p>カンバスダッシュボードのリッチテキスト（段落）フィールドの内容によって、プランニングレコードを検索できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#find-and-select-existing-classic-reports-more-easily-in-canvas-dashboards">Canvas ダッシュボードで既存のクラシックレポートをより簡単に検索して選択できます</a></p>
                <p>レポートリストでは、カンバスダッシュボードに追加する際に、適切なクラシックレポートを見つける方法が増えました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-reports.md#rich-text-formatting-preserved-in-pdf-exports-of-legacy-reports-and-lists">PDFのレガシーレポートとリストの書き出しに保持されるリッチテキスト形式</a></p>
                <p>従来のレポートまたはリストをPDFに書き出すときに、リッチテキストカスタムフィールドに適用した書式が表示されるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### 機能強化の要求

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-requests.md#redesigned-requests-landing-page-for-the-new-requests-experience">新しいリクエストエクスペリエンス用にリクエストランディングページを再設計</a></p>
                <p>リクエストランディングページにはページヘッダーが再設計され、リクエストキューを検索するための検索ボックスには「+ リクエスト」ボタンが追加されました。</p>
            </td>
            <td><p>2026年12月2日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

### その他の機能強化

<table>
    <tbody>
        <tr>
            <td><strong>機能</strong>
            </td>
            <td><strong>プレビュー</strong></td>
            <td><strong>迅速リリース</strong></td>
            <td><strong>四半期ごと</strong></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#redesigned-new-and-export-buttons-in-enhanced-lists">拡張リストの「新規」ボタンと「書き出し」ボタンを再設計</a></p>
                <p>強化リストの「新規」、「追加」、「書き出し」ボタンが一致し、新しい青い「追加」、「書き出し」ボタンが表示されるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#add-custom-sections-to-organize-enhanced-views">カスタムセクションを追加して拡張ビューを整理する</a></p>
                <p>拡張リストでカスタムセクションを作成して、マイビュー、共有ビュー、システムビューと並べて、ビューを整理できるようになりました。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#changes-to-copying-a-view-in-an-enhanced-list">拡張リストでのビューのコピーの変更</a></p>
                <p>新しい「コピー」オプションでは、編集できないビューがコピーされ、環境設定でコピーすると、変更内容をコピーできるようになりました。また、管理しているビューをコピーできます。</p>
            </td>
            <td><p>2026年12月3日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
<!--
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#filter-date-fields-by-relative-dates-in-enhanced-lists">Filter date fields by relative dates in enhanced lists</a></p>
                <p>You can now filter date fields by relative dates, such as "Is today" or "Is this month," in enhanced lists.</p>
            </td>
            <td><p>December 3, 2026</p></td>
            <td><p>December 17, 2026</p></td>
            <td><p>January 21, 2027</p></td>
        </tr>
-->
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#updated-look-and-feel-for-the-summary-panel-for-tasks-issues-and-documents">タスク、問題、ドキュメントの概要パネルのルックアンドフィールを更新しました</a></p>
                <p>概要パネルのルックアンドフィールが更新され、情報とフィールドが別々のタブに整理されます。</p>
            </td>
            <td><p>2026年11月19日（PT）</p></td>
            <td><p>2026年12月17日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#see-the-total-record-count-in-enhanced-lists">強化リストの合計レコード数を確認する</a></p>
                <p>拡張ビューにアイテムの合計数が表示され、ビューのフィルタリング、検索、変更に伴ってカウントが更新されるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#better-visibility-of-quick-search-findings-in-enhanced-lists">強化されたリストでのクイック検索の結果の可視性の向上</a></p>
                <p>強化されたリストのクイック検索では、すべてのアイテム間で一致する項目を強調表示するのではなく、一致する項目のみを表示するようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#updates-to-enhanced-lists">拡張リストの更新</a></p>
                <p>拡張リスト内のすべてのグループを展開または折りたたむことができるようになり、使用可能なビュータイプが1つしかない場合にビュータイプを選択する必要がなくなりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#multiple-screens-updated-to-enhanced-lists">複数の画面を拡張リストに更新</a></p>
                <p>レイアウトテンプレートとイベント通知リストで、拡張リスト形式が使用されるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
        <tr>
            <td>
                <p><a href="/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-other.md#show-or-hide-hours-in-the-calendar-report-week-view">カレンダーレポートの週ビューでの時間の表示と非表示の切り替え</a></p>
                <p>カレンダーレポートの週表示で、その日の時間を表示または非表示にできるようになりました。</p>
            </td>
            <td><p>2026年10月29日（PT）</p></td>
            <td><p>2026年11月12日（PT）</p></td>
            <td><p>2027年1月21日</p></td>
        </tr>
    </tbody>
</table>

## その他のエリアに関するリリースノート

* [Adobe Workfront Fusion リリース アクティビティ &#x200B;](https://experienceleague.adobe.com/ja/docs/workfront-fusion/using/fusion-release-activity/fusion-release-activity)。
* [Adobe Workfront計画リリース アクティビティ &#x200B;](/help/quicksilver/product-announcements/product-releases/planning-release-activity/planning-release-activity-article-index.md)。

現時点では、リリースには以下に関するアップデートは含まれていまません。

* シナリオプランナー
* プルーフ
* 目標

## デスクトッププルーフビューアーのアップデート

### バージョン 2.4.0

>[!NOTE]
>
>すべてのユーザー向けの実稼動リリース：2026年11月11日（PT）

Desktop Proofing Viewerがバージョン 2.3.0からバージョン 2.4.0に更新されました。 このアップデートには内部ツールのアップデートが含まれており、エンドユーザーの機能には影響しません。

このアップデートは、Mac と Windows の両方に対応しています。

デスクトップ校正ビューアのダウンロードと更新について詳しくは、[&#x200B; デスクトップ校正ビューアの更新](/help/quicksilver/review-and-approve-work/proofing/use-the-desktop-proofing-viewer/update-the-desktop-proofing-viewer.md)を参照してください。

### バージョン 2.3.0

>[!NOTE]
>
>プレビュー：2026年10月27日（PT）
>すべてのユーザー向けの実稼動リリース：2026年10月28日（PT）

デスクトップ校正ビューアがバージョン 2.3.0に更新されました。 このアップデートには、次の変更が含まれます。

* 複数のバージョンを移動中にスクリーンショットの下のリンクをクリックすると、複数のタブでページが開くインタラクティブプルーフの問題を解決しました。 リンクが1つのタブでページを開くようになりました。

* パフォーマンスとセキュリティを向上させるために、基盤となるフレームワーク（Electron）をChrome バージョン 156で実行される最新バージョンに更新しました。

デスクトップ校正ビューアのダウンロードと更新について詳しくは、[&#x200B; デスクトップ校正ビューアの更新](https://experienceleague.adobe.com/ja/docs/workfront/using/review-and-approve-work/proofing/use-the-desktop-proofing-viewer/update-the-desktop-proofing-viewer)を参照してください。

## お知らせ

### AI アシスタントは、2027年4月15日以降ご利用いただけなくなります

2026年9月から、AI アシスタントは、業務を遂行するための会話型インターフェイスであるCX Enterprise Coworkerに移行中です。 AI アシスタントは、2027年4月15日以降ご利用いただけなくなります。

現在、AI アシスタントを使用して作業の要約、情報の検索、ヘルプの取得などを行っている場合は、その日付より前に、代わりにCoworkerを使用することを計画してください。

共同作業者について詳しくは、[WorkfrontでのCX Enterprise Coworkerの概要](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)を参照してください。

### Workfront Planningのアイデア創出スペースがOpen Betaで利用可能に

>[!NOTE]
>
>プレビュー：2026年11月12日（PT）
>プロダクション高速リリース：2026年11月12日（PT）
>すべての人のための制作：2026年11月12日
>[!BADGE 同時リリース &#x200B;]{type=Neutral}

>[!NOTE]
>
>この機能は、オープンベータプログラムとして利用できます。 アイデア創出スペースは、ワークフローパッケージに加えて、Workfront計画パッケージを購入したお客様のみが利用できます。 Workfront Planningをスタンドアロン製品として購入したお客様は使用できません。

Workfront計画には現在、アイデア創出スペースが含まれています。このスペースでは、アイデアをキャプチャ、整理、調整、評価して、それらを実行可能な作業に変えることができます。 アイデア創出スペースは、関係者がブレインストーミングを一元化し、優先順位を調整して、承認されたコンセプトをプランニングワークフローにシームレスに移行するのに役立ちます。

CX Enterprise Coworkerを使用して、アイデア創出ブリーフを作成し、ファイルまたはWorkfront Planning レコードに書き出せるようになりました。

アイデア創出スペースを活用すると、次のことが可能になります。

* チームや関係者とアイデアを出し合い、共同作業をおこないます。
* 受け入れプロセスを可視化することで、アイデアを整理、評価、優先順位付けできます。
* 承認されたアイデアをプランニングのレコードやワークフローに変換。

詳しくは、[Workfront Planningのアイデア創出スペースの基本を学ぶ](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md)を参照してください。

### 担当業務リストビューの従来の請求および原価率フィールドの廃止

時間の経過とともに、レート情報を維持するためのより包括的でスケーラブルなアプローチを提供する、強化されたレート管理機能と専用のジョブロール体験が導入されました。 そのため、料金管理は、リストベースの管理ワークフローではなく、専用のエクスペリエンスに移行しています。

2027年1月のリリースでは、従来のフィールド **Billing Per Hour**&#x200B;および&#x200B;**Cost Per Hour**&#x200B;は、Workfront APIまたはフィルター/ビュー/グループ化の設定（ダイレクト参照とテキストモードの計算列の両方）を含むジョブロールリストビューでは使用できなくなります。

これらのフィールドは1月まで使用できますが、正しく機能しない可能性があります。 担当業務リストビューに現在&#x200B;**時間当たりの請求**&#x200B;および&#x200B;**時間当たりのコスト** フィールドを表示している管理者は、ワークフローを更新して、推奨される料金管理エクスペリエンスを使用して担当業務の料金を管理およびレビューする必要があります。

* 担当業務/料金ページから担当業務の料金に直接アクセスして管理できます。
* レートレポートを使用して、役職をまたいでレート情報をレビュー、分析、レポートします。

レポートの代わりに、推奨されるテキストモードコードを使用できます（必要に応じて`costRates`または`billingRates`を使用してください）。

    &quot;&#39;
    displayname=Test
    listdelimiter=&lt;br>
    listmethod=nested （costRates）.lists
    type=iterate
    valueexpression=CONCAT （{startDate},&quot; - &quot;,{endDate},&quot;: &quot;,{value}） 
    valueformat=HTML
    &quot;&#39;

担当業務率について詳しくは、[担当業務の作成と管理](/help/quicksilver/administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)を参照してください。

<!--

### Workfront Maintenance Updates

For information about the maintenance updates made during the First Quarter 2027 release, see [Workfront Maintenance Updates](https://experienceleague.adobe.com/docs/workfront-known-issues/releases/current-updates.html?lang=ja).

-->

### トレーニングの更新

各 Adobe Workfront 製品リリースの学習プログラム、学習パス、ビデオ、ガイドに加えられた最新の更新を確認します。 詳しくは、[Workfront チュートリアルページ](https://experienceleague.adobe.com/docs/workfront-learn/tutorials-workfront/home.html?lang=ja)の「新機能」の節を参照してください。
