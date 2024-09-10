# 権限
```
# 権限を変更
chmod -R 777 /var/www/html/sample-project/storage
```

<br>

# Apache
httpd.conf<br>
```shell
<Virtualhost "サーバ名:80">
  ServerName サーバ名
  Documentroot "ドキュメントルート"
  <Directory "ドキュメントルート">
     AllowOverride All # ドはまりポイント なぜかこれが必要
  </Directory>
</Virtualhost>
```
<br>

# メール
.env<br>
ユーザ名とパスワードは必須ではない。（SMTPサーバによっては不要なことがある）<br>

<br>
