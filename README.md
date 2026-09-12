# Inlyra Mail — signed APK releases

Inlyra Mail is a personal Android email app for Gmail and standard IMAP/SMTP accounts.

このリポジトリは、ソースコードを公開せずに、正式署名済みAPKを配布するためのものです。Google Play版ではありません。

## Download

Download the latest APK from the [Releases](https://github.com/dhinsk65-create/Inlyra-mail-releases/releases) page.

### Inlyra Mail 2.0

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-2.0.apk`
- SHA-256: `2226657AF366474CC2F40EA28A1DC62B49B0215908A3DB8FE1D8E1418F8D01D5`

同期結果・キャッシュ・通知の整合性を中心に見直しました。アーカイブや各フォルダーの一覧と件数のズレを抑え、既読後にロック画面の新着通知が残り続ける状態を抑制しています。メール詳細画面の上部操作とGmailアプリパスワード案内も整理しました。

主な更新内容:

- アーカイブ・フォルダーの件数を、現在の同期セッションで確認できた結果だけ表示
- アーカイブ選択をサーバー側のフォルダー状態に合わせ、件数と一覧のズレを抑制
- 受信一覧・既読状態・新着通知を再照合
- HTML表示／テキスト表示を切り替えるメール詳細画面の上部操作を整理
- Gmailアプリパスワード作成手順を番号付きで案内
- プッシュ受信待機通知をロック画面に表示しない専用通知チャンネルへ分離

検証:

- Android単体テスト: 340件成功
- Android Lint: 問題0件
- 正式署名APK: APK Signature Scheme v2で検証済み
- Version 2.0 / versionCode 24

### Inlyra Mail 1.9

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-1.9.apk`
- SHA-256: `531910170288A9D014451F311BD5CDF32E67C529F321CF5C4CB9B9446F469EA2`

Androidのデフォルトアプリ設定でメールアプリとして認識されるためのIntent対応と、外部アプリからのメール作成・添付共有を追加しました。

主な更新内容:

- Androidの「デフォルトのアプリ > メール」に表示されるためのメールアプリ識別に対応
- `mailto:`リンクから宛先、CC、件名、本文を引き継いで作成画面を開けるよう改善
- 外部アプリからのメール作成と、1件または複数件の添付ファイル共有に対応
- 外部添付ファイルをアプリ内の下書き領域へコピーし、共有元の一時URIに依存しないよう改善

検証:

- Android単体テスト: 312件成功
- Android Lint: 問題0件
- 正式署名APK: APK Signature Scheme v2で検証済み
- Version 1.9 / versionCode 23

※デフォルトアプリ設定の表示やメール共有時の候補表示は、Androidおよび端末メーカー側の仕様に影響されます。

### Inlyra Mail 1.8

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-1.8.apk`
- SHA-256: `AF26E22720030306FB06B5406A108EAF063881D7A8151F3A65269C4D27E2CE6F`

メールを開いたときの待ち時間と、Gmailの特殊フォルダー・バックグラウンド同期まわりを中心に見直しました。

主な更新内容:

- キャッシュにない本文は、表示できる本文を先に出し、添付ファイルや完全な取得を後段で処理
- 新着メールとフォルダー本文の先読みを整理し、取得済みの本文を重複して取得しないよう改善
- GmailのArchive／All Mailが別名で複数表示される場合を整理し、保存済みのフォルダー一覧を先に表示
- IDLE接続の更新・再接続を見直し、接続中のアカウントへの重複した定期同期や再試行を抑制
- ロック中のプッシュ受信を設定から選択可能にし、再起動後の待ち受け復帰に対応
- プッシュ待機通知を通常の新着通知・未読バッジと分離
- フィルターで選択できるラベルを対象アカウントの範囲に合わせて表示
- 受信箱を最上部へ戻す操作を直接ジャンプに変更し、メール一覧の再利用を追加

検証:

- Android単体テスト: 308件成功
- Android Lint: 問題0件
- 同期・キャッシュ構造チェック: 成功
- 正式署名APK: APK Signature Scheme v2で検証済み
- USB実機（Android API 36 / OPG07）でVersion 1.8 / versionCode 22の起動を確認
- APKとdex metadataを導入し、speed-profile適用を確認

※ロック画面やアプリアイコンの通知表示は、Androidおよび端末側の通知設定の影響を受けます。

### Inlyra Mail 1.7

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-1.7.apk`
- SHA-256: `26615790DF891E1EFD7CAA092B6C8DEFFD3FD7038377BEC52CF1B2DB4034EB29`

主な更新内容:

- 入力停止後の下書き自動保存に対応
- 未キャッシュ本文を前景専用の接続で取得し、新着本文の先読み優先度を改善
- 新着1通が通知バッジで2通と数えられる場合がある問題を修正
- 同期失敗と再接続待ちの詳細を設定の同期画面へ集約
- 起動時最適化の表示をBaseline Profileの適用状態に合わせて簡潔化
- Gmailの特殊フォルダー探索とバックグラウンド巡回を抑え、通信量と電池消費を軽減
- Androidの省電力設定による通知遅延の案内を追加

検証:

- Android単体テスト: 294件成功
- Android Lint: 問題0件
- 同期・キャッシュ構造チェック: 成功
- 同期診断ログ2,000件: 失敗・再試行0件
- 正式署名APK: APK Signature Scheme v2で検証済み

### Inlyra Mail 1.6

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-1.6.apk`
- SHA-256: `F116FEB4FF84AB0D15623C27ECC7D25434F24782654EC905C5134457FC08D1BC`

主な更新内容:

- 受信箱・フォルダーのヘッダーと本文キャッシュを分離し、表示準備済みの本文だけを再利用
- フォルダーと過去メールのバックグラウンド取得を細分化し、表示中のメールを優先して先読み
- アカウント単位の同期ロックと処理優先度を整備し、手動更新・IDLE・バックグラウンド処理の競合を抑制
- Gmail/IMAPの接続、取得、キャッシュ処理を診断ログと所要時間で確認できるよう改善
- 全受信箱の未読数を基準に通知バッジを再計算し、端末側の通知グループ混在による誤表示を抑制
- サイドメニュー最上部のInlyra Mailから「全ての受信箱」へ移動できるよう改善
- 回帰テストとレビューゲートを追加

検証:

- Android単体テスト: 288件成功
- Android Lint: 問題0件
- 同期・キャッシュ構造チェック: 成功
- 正式署名APK: APK Signature Scheme v2で検証済み

### Inlyra Mail 1.4

- Android 8.0（API 26）以上
- Gmail / IMAPアカウント合計5件まで
- Gmailはアプリパスワード方式（OAuthは未対応）
- APK: `Inlyra-Mail-1.4.apk`
- SHA-256: `1BC170482C7CC557B408E5F5E01BED19F0BEEE2CE151C48C27909B35E712376E`

主な更新内容:

- 暗号化した設定バックアップと復元に対応
- 同期状態、診断ログ、失敗操作の再試行を整備
- IMAP IDLE、定期同期、フォルダー一覧の復帰・キャッシュ処理を改善
- 低性能端末向けを含む回帰テストを拡充

### Previous releases

過去版のAPKと更新履歴は[Releases](https://github.com/dhinsk65-create/Inlyra-mail-releases/releases)で確認できます。

## Install and update

AndroidのファイルアプリまたはブラウザーからAPKを開き、表示される案内に従ってインストールしてください。更新時は既存アプリをアンインストールせず、同じAPKを上書きインストールします。アンインストールすると端末内のアカウント設定、キャッシュ、下書きが削除される場合があります。

初回インストールでは、Androidの「不明なアプリのインストール」を、APKを開くアプリに対して一時的に許可する必要があります。

## Privacy and support

- [一般案内サイト](https://dhinsk65-create.github.io/Inlyra-mail-site/index.html)
- [プライバシーポリシー](https://dhinsk65-create.github.io/Inlyra-mail-site/privacy.html)

## Feedback

不具合報告や感想は、[Issues](https://github.com/dhinsk65-create/Inlyra-mail-releases/issues)または一般案内サイトのサポート方法からお知らせください。端末名、Androidバージョン、アプリバージョン、再現手順を添えると調査しやすくなります。

## English summary

This is a direct signed-APK distribution channel. The source code is not included. Inlyra Mail is free to use.
