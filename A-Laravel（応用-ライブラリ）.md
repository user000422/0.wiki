# Fortify（フォーティファイ）
フロントエンドに依存しないバックエンド認証。<br>
強み : あらゆる実装を簡単にカスタムできる。<br>
ログイン、登録、パスワードリセット、メール認証。<br>
ルートとコントローラーを提供するだけ。<br>
ヘッドレス認証ライブラリである。<br>

Laravel9に導入してみた。 https://qiita.com/MS-0610/items/d86c0936b4b06aedc759<br>
ベテランのおすすめ「Fortifyをカスタムして使うのが一番。」<br>
ベテランのおすすめ「自分が今から使うならFortify。」<br>

**■導入**<br>
```shell
cd [Laravelプロジェクト]

# インストール fortify
composer require laravel/fortify
php artisan fortify:install

php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"
php artisan migrate
```

**■使用機能の有効化（無効化）**<br>
`config/fortify.php`<br>
使う機能のみを有効化することができる仕組みがあります。<br>
JetStreamを使用しない場合は「registration」「resetPasswords」「emailVerification」のみ有効にすること。<br>

**■ビュー用のルーティングを無効化する**<br>
`config/fortify.php`<br>
`'views' => false,`<br>

<br>

# Jetstream
スターターキット。<br>
ログイン、登録、メール認証、二要素認証、セッション管理、チーム管理。<br>
`Tailwind` を使用した設計。<br>
オプションでAPIサポート（`Laravel Sanctum`）。<br>
オプションで2つのフロントエンドスタックを選択する。（`Livewire` `Inertia.js`）<br>

<br>