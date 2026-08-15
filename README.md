# Inlyra Mail — signed APK releases

Inlyra Mail is a personal Android email app for Gmail and standard IMAP/SMTP accounts.

このリポジトリは、ソースコードを公開せずに、正式署名済みAPKを配布するためのものです。Google Play版ではありません。

## Download

Download the latest APK from the [Releases](https://github.com/dhinsk65-create/Inlyra-mail-releases/releases) page.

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
