# SPOT サイト監視

WordPress プラグインの配布専用リポジトリです。

[最新版のプラグイン ZIP](https://github.com/spot-web-jp/spot-site-monitor-releases/releases/latest/download/spot-site-monitor.zip) を使用してください。GitHub が生成する Source code にはプラグインが含まれません。

## 導入

WordPress 4.3 以上、PHP 5.6 以上が対象です。保守中のバージョンでの利用を推奨します。マルチサイトではネットワーク全体で有効化します。監視の利用には管理者から発行される受信先と専用トークンが必要です。

設定した受信先に、公開URL・PHP版・WordPressとプラグイン・テーマの構成、使用状況、更新候補を約6時間ごとに送信します。マルチサイトでは非公開サイトを含む稼働サイトのURLも対象です。

## 更新

0.3.0以降は有効化中にGitHub Releasesの更新情報を取得します。監視用トークンはGitHubに送信しません。自動更新を希望する場合、WordPress 5.5以降はプラグイン一覧で、それ以前は「設定 → SPOT サイト監視」で有効にしてください。更新にはOpenSSLと正常に動作するWP-Cronが必要です。

配布物は spot-site-monitor.zip、update.json、update.sig の3点です。インストール済みの公開鍵で更新情報のRSA署名を検証し、ZIPのSHA-256を照合します。初回導入時は提供元と配布物を確認してください。
