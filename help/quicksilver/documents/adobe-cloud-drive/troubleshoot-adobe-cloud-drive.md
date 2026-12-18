---
content-type: reference
product-area: documents;workfront-integrations
navigation-topic: adobe-cloud-drive
title: Adobe Cloud Driveのトラブルシューティング
description: MacおよびWindows上のAdobe Cloud Driveに関する一般的な問題に対する制限事項、パフォーマンスに関する考慮事項、解決策を確認します。
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 96f041052606397bfb36b715ee358a66671d74b8
workflow-type: tm+mt
source-wordcount: '1169'
ht-degree: 0%
---
# Adobe Cloud Driveのトラブルシューティング

この記事では、Adobe Cloud Driveの制限事項、注意すべきパフォーマンスに関する考慮事項、発生する可能性のある一般的な問題の解決策について説明します。

Adobe Cloud Driveの操作について詳しくは、[Adobe Cloud Driveの使用](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md)を参照してください。

## 制限事項

### ファイルとフォルダーの操作

* プロジェクトフォルダーは、トップレベルでは読み取り専用です。 Adobe Cloud Driveから名前を変更、削除、または移動することはできません。 プロジェクトを作成、名前変更または削除するには、Workfront web インターフェイスを使用します。
* プロジェクトフォルダー内のファイルとフォルダーの操作は完全にサポートされています。

### ファイルとパスの制限

* どのプラットフォームでもファイル名は255文字を超えることはできません。
* 完全なファイルパス（すべてのフォルダー名にファイル名を加えたパス）は、1024文字を超えることはできません。 パスがこの制限を超えるファイルは、Workfront web インターフェイスに表示されていても、Adobe Cloud Driveには表示されません。
* ファイルに「**フルパスが長すぎます**」エラーが表示された場合は、フォルダー名を短くするか、フォルダーのネストの深さを減らして、パスを制限内にします。

### ストレージ

* Adobe Cloud Driveに保存されたファイルは、デバイスのディスク容量をローカルで使用します。
* クラウドのみのファイルでは、ローカルストレージは使用されません。
* 不要になったファイルのオフラインアクセスを削除します。 詳しくは、[Adobe Cloud Driveの使用](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md)の「[&#x200B; オフラインアクセスを削除して空き容量を増やす](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md#remove-offline-access-to-free-up-space)」を参照してください。

## パフォーマンスに関する検討事項

* **ファイルサイズ：**&#x200B;同期に必要な時間は、ファイルサイズによって異なります。 通常、大きなファイルの場合は時間がかかります。
* **ネットワーク速度：**&#x200B;接続を高速化すると、同期パフォーマンスが向上します。 同期は、中断後に自動的に再開されます。
* **初回アクセス：** ファイルは、初回アクセス時にオンデマンドでダウンロードされます。 ファイルがローカルにキャッシュされるため、以降のアクセスは高速になります。

## 一般的な問題

### Adobe Cloud Driveが表示されない

**考えられる原因：**

* Adobe Cloud Driveがインストールされていません。
* インストールは正常に完了しませんでした。
* お客様の組織は、Adobe クラウドストレージをサポートするWorkfrontのバージョンを使用していません。

**解決策：**

* Adobe Cloud Driveがインストールされていることを確認します。 **アプリケーション** （Mac）または&#x200B;**プログラム** （Windows）を確認します。
* Adobe Cloud Driveを手動で起動します。
* お客様の組織がWorkfront クラウドストレージをサポートするWorkfrontのバージョンを使用していることを確認するには、Adobe管理者にお問い合わせください。
* 必要に応じて、Adobe Cloud Driveを再インストールします。 詳しくは、[Adobe Cloud Driveのインストール &#x200B;](/help/quicksilver/documents/adobe-cloud-drive/install-adobe-cloud-drive.md)を参照してください。

### Adobe Cloud Drive アイコンがメニューバーまたはタスクバーに表示されない

**考えられる原因：**

* メニューバー（Mac）またはシステムトレイ（Windows）には、アイコンを表示するための十分なスペースがありません。

**解決策：**

* **Mac:** Cmdを押したまま、既存のメニューバーアイコンをドラッグして並べ替えまたは削除し、Adobe Cloud Drive アイコンのスペースを作成します。
* **Windows:** タスクバーの上向き矢印（**非表示アイコンを表示**）をクリックして、Adobe Cloud Drive アイコンを見つけ、表示領域にドラッグします。

### Finderの「場所」にAdobe Cloud Driveが表示されない（Macのみ）

**考えられる原因：**

* Adobe Cloud Driveに対して&#x200B;**サイドバーから削除**&#x200B;が選択されました。
* **クラウドストレージ**&#x200B;は、Finderのサイドバー設定でオフになっています。

**解決策：**

1. **Finder** ウィンドウを開き、メニューバーから&#x200B;**Finder > Settings...** （または以前のmacOS バージョンでは&#x200B;**Preferences...**）を選択します。
1. **サイドバー** タブをSelectします。
1. **場所**&#x200B;で、**クラウドストレージ**&#x200B;の横にあるチェックボックスをオンにします。
1. **クラウドストレージ**&#x200B;が既にチェックされている場合は、チェックを外してから数秒待ってから、再度チェックしてサイドバーを更新します。
1. 新しいFinder ウィンドウを開き、**場所**&#x200B;の下に&#x200B;**Adobe Cloud Drive**&#x200B;が表示されるかどうかを確認します。


### プロジェクトが表示されない、または一部のプロジェクトが見つからない

**考えられる原因：**

* プロジェクトにアクセスできません。
* 同期が完了していません。
* ネットワーク接続に問題があります。

**解決策：**

* Workfront web インターフェイスでプロジェクトへのアクセスを確認します。
* ネットワーク接続を確認します。
* Adobe Cloud Driveからログアウトし、再度ログインします。

### ファイルが同期されていません

**考えられる原因：**

* ネットワーク接続に問題があります。
* ファイルまたはフォルダーに同期エラーがあります。
* 十分なディスク容量がありません。

**解決策：**

* インターネット接続を確認します。
* 十分なディスク容量があることを確認します。
* 同期エラーについては、ファイルのステータスインジケーターを確認してください。 詳しくは、[Adobe Cloud Driveを使用](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md)の[&#x200B; ファイル ステータス インジケーター](/help/quicksilver/documents/adobe-cloud-drive/use-adobe-cloud-drive.md#file-status-indicators)を参照してください。
* Adobe Cloud Driveを再起動します。
* システムトレイ（Windows）またはメニューバー（Mac）でAdobe Cloud Driveのステータスを確認します。

### ファイルを開くことができません

**考えられる原因：**

* ファイルはクラウドのみのファイルで、ダウンロードに失敗しました。
* ファイルを開くのに必要なアプリケーションがインストールされていません。
* ファイルが破損しています。

**解決策：**

* ファイルのステータスインジケーターを確認します。
* 必要なアプリケーションがインストールされていることを確認します。
* ファイルを右クリックし、**このデバイスを常に保持**&#x200B;を選択してから、もう一度開いてください。
* Workfront web インターフェイスでファイルが破損していないことを確認します。

### 同期が遅い

**考えられる原因：**

* ファイルが大きいです。
* ネットワーク接続が遅い。
* 多くのファイルが同時に同期されています。

**解決策：**

* 大きなファイルには注意してください。 同期は再開できるので、中断した後に中断したところから再開されます。
* ネットワークの速度を確認します。
* 同時ファイル操作の数を制限します。
* オフラインアクセスが必要な場合を除き、大きなファイルはクラウドでのみ管理します。

### オフラインファイルの容量が多すぎます

**解決策：**

* オフラインファイルを右クリックし、**空き容量**&#x200B;を選択します。
* ディスク容量を定期的に確認します。
* クラウドのみのモードでは、大きなファイルにはめったにアクセスできません。

### ファイルやフォルダーを作成、編集、削除することはできません

**考えられる原因：**

* プロジェクトフォルダーを作成、名前変更、または削除しようとしています。 プロジェクトフォルダーは、トップレベルでは読み取り専用です。
* プロジェクトは読み取り専用なので、そのプロジェクト内でファイルやフォルダーを作成、編集、削除することはできません。

**解決策：**

* プロジェクトを作成、名前変更または削除するには、Workfront web インターフェイスを使用します。
* プロジェクトの所有者に、編集アクセス権を持つプロジェクトを共有するように依頼します。

<!-- Courtney check me: Three new troubleshooting entries below added for Adobe Cloud Drive v1.2.0, per helpxNewFeature.pdf. The PDF's solution wording was minimal, so verify steps and macOS menu paths. -->

### 「クラウドにアップロード」オプションは使用できません

**考えられる原因：**

* Macでは、Adobe Cloud Drive Finder Helperは有効になっていません。

**解決策：**

* Macで、**System Settings** > **General** > **Login Items &amp; Extensions**&#x200B;に移動し、Adobe Cloud Drive Finder Helperが有効になっていることを確認します。

### デスクトップ、ドキュメント、またはダウンロードからのアップロードが認証エラーで失敗する（Mac）

**考えられる原因：**

* Adobe Cloud Driveには、デスクトップ、ドキュメント、またはダウンロードフォルダーにアクセスする権限がありません。
* 必要なフォルダーアクセス権限は、macOS設定で無効になっています。

**解決策：**

1. **システム設定** > **プライバシーとセキュリティ** > **ファイルとフォルダー**&#x200B;に移動します。
1. 関連するフォルダーへのAdobe Cloud Drive アクセス権を付与します。
1. アップロードを再試行してください。

### 複数のFinder Sync プロセスが表示される（Mac）

**考えられる原因：**

* macOSでは、通常の操作の一環として、Activity Monitorに2～3個のAdobe Cloud Drive Finder Sync プロセスが表示される場合があります。

**解決策：**

* アクションは必要ありません。 Adobe Drive Finder Sync プロセスを2～3回実行すると、動作が期待されます。

## ヘルプを表示

ライセンスに関するご質問、プロジェクトへのアクセスに関する問題、組織固有の設定については、Workfront管理者にお問い合わせください。

Adobe サポートとログを共有するには、[Adobe ログコレクターツールの実行](https://helpx.adobe.com/jp/creative-cloud/apps/troubleshoot/diagnostics-repair-tools/run-log-collector-tool.html)の手順に従います。

## ベストプラクティス

* **オフライン作業を計画します。** 旅行前にファイルをダウンロードしたり、接続性の低い地域で作業したりします。
* **同期ステータスを監視します。** アプリケーションを閉じる前に、ファイルインジケーターを確認します。
* **プロジェクトのフォルダー構造に従います。** プロジェクトオーナーの意図に沿って、プロジェクトフォルダー内でファイルを整理します。
* **わかりやすいファイル名を使用します。** チームメンバーが必要なものを見つけられるよう支援。
* **重複を作成しないでください。** ファイルの不要なコピーを作成しないでください。

