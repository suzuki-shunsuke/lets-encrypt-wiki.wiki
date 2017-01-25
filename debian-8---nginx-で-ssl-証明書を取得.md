https://letsencrypt.jp/usage/install-certbot.html#Debian8

## Jessie backports リポジトリを有効化

```
deb http://ftp.debian.org/debian jessie-backports main
```

を /etc/apt/sources.list に追記

## certbot をインストール

```
$ sudo apt-get install certbot -t jessie-backports
```

## 証明書の自動更新

Debian パッケージ版の Certbot クライアントは、自動的に cron ジョブを /etc/cron.d/certbot に追加する。
この cron ジョブは、毎日2回 certbot renew を実行して、有効期限が近い SSL/TLS サーバ証明書を自動的に更新する。

当然、cronデーモンを起動しておく必要がある。

## SSL/TLS サーバ証明書を取得

certbotが80, 443ポートを使用するため、予めそれらのポートは開けておく必要がある。

```
# TUIが起動
$ certbot certonly --standalone -d ドメイン
```

証明書などが /etc/letsencrypt にインストールされる

* サーバ証明書と中間証明書が結合されたファイル: /etc/letsencrypt/live/ドメイン名/fullchain.pem
* 秘密鍵 /etc/letsencrypt/live/ドメイン名/privkey.pem

### TUIでの操作

* メールアドレスの入力
* 利用規約への同意