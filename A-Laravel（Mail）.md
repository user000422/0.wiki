# 開発準備
公式（Laravel 10）: https://readouble.com/laravel/10.x/ja/mail.html<br>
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
<br>

**■Mailableクラスの作成**<br>
```shell
php artisan make:mail TestMail
```

**■Mailableクラスの編集**<br>
```php
use Illuminate\Mail\Mailables\Address;

// データの連携が必要な場合は引数でデータを受け取る
public function __construct($name)
{
    $this->name= $name;
}

public function envelope(): Envelope
{
    return new Envelope(
        // from
        from: new Address('jeffrey@example.com', '送信者'),
        // subject（件名）
        subject: 'Sample Mail',
    );
}

// ビューの設定
public function content(): Content
{
    return new Content(
        // 本文のビュー
        view: 'emails.sample',
        // メール本文にデータを埋め込む場合
        with: ['name' => $this->name,],
    );
}
```

**■メール本文**<br>
viewで定義する。<br>
公式推奨ディレクトリ名 : `resources/views/emails`<br>

**■コントローラー設定**
```php
use Illuminate\Support\Facades\Mail;
use App\Mail\TestMail;
public function send()
{
    Mail::to('test@example.com')->send(new TestMail());
    return redirect('sample'); // 送信後ページ
}
```

■ルーティング<br>
```php
Route::get('/mail/send', [SampleController::class, 'send']);
```

<br>

# （応用）開発環境でSSLを無視したい
※Laravel 11<br>
`config/mail.php`<br>
```php
        'smtp' => [
            'transport' => 'smtp',
            // 省略
            'verify_peer' => false, // 追加
        ],
```

<br>

# （応用）postfix設定
`.env`<br>
```shell
MAIL_MAILER=smtp
MAIL_SCHEME=null
MAIL_HOST=d39150e0b162 # 適切なホスト
MAIL_PORT=25
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

<br>

