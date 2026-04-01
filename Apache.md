# ノウハウ
```shell
# httpd.conf

# セキュリティ的にこれは確定でよい
<Directory />
    AllowOverride none # すべて拒否
</Directory>
```

<br>

# 操作

|     | RHEL6 | RHEL8 | RHEL9 |
| --- | --- | --- | --- |
| 導入 | `yum install httpd` | `dnf install httpd` | `dnf install httpd` |
| 起動 |  |  | `systemctl start httpd` |

**バーチャルホスト一覧を確認**<br>
```shell
/usr/sbin/httpd -t -D DUMP_VHOSTS
```
<br>


```shell
# バージョン確認
httpd -v

# 色んな情報（VirtualHostの確認に使用した）
httpd -S
```
<br>

```shell
# 再起動
service httpd restart
```
```shell
# RHEL

# 状態確認
systemctl status httpd
service httpd status

# 設定反映
systemctl reload httpd

# 起動
systemctl start httpd
service httpd start

# 停止
systemctl stop httpd

# 自動起動
systemctl enable httpd.service
```
<br>

# httpd.conf
```shell
# エラーログに記録されるレベルを設定
LogLevel notice

<Directory />
  Require all denied  # 全て拒否
  Require all granted # 全て許可

  Deny from all  # 全て拒否
  Allow from all # 全て許可

  AllowOverride All  # .htaccessを全て有効
  AllowOverride None # .htaccessを全て無効
</Directory>
```

**■エイリアス**<br>
アクセスされるパスのルーティングを設定。
```shell
Alias /json "/var/www/html/json"
```
<br>

<br>

# .htaccess
HTTP（HTTPS）接続を制御する（SSHなどは制御しない）<br>
修正後サーバの再起動などは必要ない<br>
```shell
# 接続許可（指定IP）
Require ip 000.000.000.000
```

```shell
# 特定のファイルへのアクセスを特定のIPからのみ許可（特定ファイルのディレクトリに.htaccessを格納）
<Files "sample.html">
    Require ip 0.0.0.0
</Files>
```

<br>

**URLリダイレクト**<br>
confファイルで「mod_rewrite.so」を読み込ませる必要がある<br>

```shell
RewriteEngine on
RewriteRule from.html to.html
```

```shell
# 特定のIP以外は404にリダイレクト
RewriteEngine on

# このIPのみ404にはリダイレクトしない
RewriteCond %{REMOTE_ADDR} !^111.1111.111.1111$
RewriteRule ^.*$ - [NC,R=404,L]
```

```shell
# 503の場合指定ファイルを表示する
ErrorDocument 503 /maintenance.html

# 全てのリクエストを503にする
RewriteRule ^.*$ - [R=503,L]
```

<br>

**URL拡張子なしでアクセス**<br>
```shell
RewriteCond %{REQUEST_FILENAME}\.html -f
RewriteRule ^(.*)$ $1.html [L]
```

<br>

# logrotate.d
ログローテーション設定 `/etc/logrotate.d` の配下 <br>

```shell
/var/log/sample/sample.log {
    daily # ローテーション間隔（daily:毎日, weekly:毎週, monthly:毎月）
    rotate 14 # 保持する世代数
    size 100M # 上限サイズ（超えたらローテート）
    compress # ローテート済みのファイルをgzipで圧縮
    missingok # ログファイルが存在しない場合エラーとしない
    create 0640 apache apache # ローテート後に空ファイルを作成（ユーザ, グループ）
}
```

<br>

# バーチャルホスト
複数のドキュメントルートを使用したくなったため。<br>

```shell
# バーチャルホスト設定を確認（どのバーチャルホストがサーバに設定されているか）
httpd -S
```

Apache設定ファイルに記載でよい<br>
`/etc/httpd/conf/httpd.conf`<br>

```
<VirtualHost *:80>
  ServerName laravel.sample.jp
  DocumentRoot /var/www/html/sample-project/public
</VirtualHost>

<VirtualHost *:80>
  ServerName sample.jp
  DocumentRoot /var/www/html
</VirtualHost>
```

<br>

# （応用）ベーシック認証
ドキュメントルートに `.htaccess` と `.htpasswd` を作成する<br>
`.htaccess` に下記を追記する。<br>
```shell
AuthUserFile /var/www/html/.htpasswd # .htpasswdを作成したパス
AuthName “Please enter your ID and password”
AuthType Basic
require valid-user 
```

`.htpasswd` に下記を追記する。<br>
パスワードは http://www.htaccesseditor.com/#a_basic で生成したものを記述。
```shell
# ユーザー:パスワード
test:pass
```

<br>

# （応用）Digest認証
`.htaccess` に下記を追記する。（要検証 検証したのはxxx.conf）<br>
```shell
AuthType Digest
AuthUserFile /etc/httpd/.htdigest # .htdigestを作成する予定のパス
AuthName “sample”
AuthDigestProvider file
require sample-user
```

記載後、下記コマンド（htdigest -c [パス] [AuthName] [requireユーザ]）<br>
`htdigest -c /etc/httpd/.digest "sample" sample-user`
<br>
