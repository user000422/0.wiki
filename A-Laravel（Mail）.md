# 開発準備
Mailtrap SMTPテストサーバを提供するサービス。<br>
公式: https://mailtrap.io/ja/<br>

**■コードサンプル**<br>
EmailTesting → InBoxes → Integration → SMTP<br>
Curl PHPプルダウンをLaravelに変更。<br>
コードサンプルを閲覧可能。<br>

<br>

# 準備
`.env`<br>
```shell
# SMTPの設定
MAIL_MAILER=smtp
MAIL_HOST=sandbox.smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=***
MAIL_PASSWORD=***
```

**■Mailableクラスの作成**<br>
```shell
php artisan make:mail TestMail
```

<br>

