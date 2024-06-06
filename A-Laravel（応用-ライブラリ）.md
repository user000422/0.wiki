# Fortify（フォーティファイ）
ベテランのおすすめ「Fortifyをカスタムして使うのが一番。」<br>
ベテランのおすすめ「自分が今から使うならFortify。」<br>

<br>

# Jetstream
スターターキット。<br>
ログイン、登録、メール認証、二要素認証、セッション管理、チーム管理。<br>
`Tailwind` を使用した設計。<br>
オプションでAPIサポート（`Laravel Sanctum`）。<br>
オプションで2つのフロントエンドスタックを選択する。（`Livewire` `Inertia.js`）<br>

**■導入**<br>
```shell
cd [Laravel project]
composer require laravel/jetstream

# 下記のどちらかを選択（livewire, inertia）
php artisan jetstream:install livewire
php artisan jetstream:install inertia

# インストール後
npm install
npm run build

# マイグレーション
php artisan migrate
```


<br>