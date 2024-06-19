# Passport
公式（Laravel 10）: https://laravel.com/docs/10.x/passport<br>
**★★ 要注意ポイント ★★**<br>
1台のサーバで検証する際はLaravelサーバを2つ起動すること。1つはデフォルトコマンド、2つ目はポート指定コマンド。<br>
<br>

【かなり良い？】API認証(Passport)機能の動作確認 https://www.wakuwakubank.com/posts/457-laravel-passport/#index_id19<br>
【ここもいい】Laravel 5.3 で Passportを試す https://blog.hinaloe.net/2016/09/15/try-passport-laravel-5-3/<br>
PKCE https://qiita.com/okmt_okmt_/items/f70c7552b0ecba3375f6<br>

Laravelアプリケーションに完全なOAuth2サーバー実装を数分で提供します。<br>
Laravel Passportを実際に体験してみる https://qiita.com/miriwo/items/857ae5d156fcdec4c65a<br>

```shell
cd [Laravelプロジェクト]

# インストール
# Laravel10までのコマンド 11からは別コマンド
composer require laravel/passport
composer require laravel/passport:^12.2 # バージョン指定
composer require laravel/passport:^11.10 # バージョン指定

# マイグレーション
php artisan migrate

# 設定ファイル、トークンを作成するために使用する暗号化キー、クライアントの作成
# storageディレクトリの中にoauth-private.key, oauth-public.keyという名前でキーが保存されます。
php artisan passport:install
# Q.Would you like to run all pending database migrations?
# yes
# Q.Would you like to create the "personal access" and "password grant" clients?
# Q.「personal access client」と「password grant client」を作成しますか？
# yes
```

PHP.iniの設定 … `extension=sodium`<br>
sodiumがなければ … `dnf install php-sodium`<br>

| Grant種類 | 説明 |
| --- | --- |
| Password Grant | 今後廃止予定。ユーザー名とパスワードを直接使ってトークンを発行。 |
| Authorization Code Grant | リダイレクトを通じてユーザーからの認可を得てトークンを発行 |
| Client Credentials Grant | アプリケーション自体が自分のクレデンシャルを使ってトークンを取得 |
| Refresh Tokens | 「アクセストークンの再発行」を行う。 |

| テーブル | 説明 |
| --- | --- |
| oauth_clients | Client情報（clientuser, client secret）（client_idはidカラム） |
| oauth_auth_codes | 認証コード（アクセストークンではない）が格納される |
| oauth_access_tokens | アクセストークンが格納される |
| oauth_auth_codesc | |

**■【必須 共通】モデル（ユーザテーブル）の編集**<br>
なぜか`use Laravel\Sanctum\HasApiTokens;`が入っていた。<br>
```php
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable
{
    use Notifiable,HasApiTokens;
}
```

**■AuthProvider.phpの編集**<br>
Laravel Passport11からは `Passport::routes()` の記述は不要。（記述したらエラー）<br>

**■【必須 共通】config/auth.phpの編集**<br>
編集後クリアすること `php artisan config:clear`
```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'api' => [
        'driver' => 'passport',
        'provider' => 'users', // 会員テーブル
    ],
],
```

**■api.php**<br>
アクセスに認可を必須にする設定？
```php
//Route::middleware('auth:sanctum')->get('/user', function (Request $request) {
Route::middleware('auth:api')->get('/user', function (Request $request) {
    return $request->user();
});
```

**■【動作確認済み】認可画面をスキップしたい場合**<br>
```shell
# まずはモデルを作成
mkdir /var/www/html/sample-app/app/Models/Passport
php artisan make:model Passport/Client
```
```php
// model 編集
// 参考 : 公式github https://github.com/laravel/passport/blob/12.x/src/Client.php
use Laravel\Passport\Client as BaseClient;

class Client extends BaseClient
{
    public function skipsAuthorization(): bool
    {
        //return $this->firstParty();
        return true; // こっちにしとけば変な事故起きない
    }
}
```

**■AuthServiceProvider**<br>
`AuthServiceProvider`
```php
public function boot(): void
{
    // 持続時間（Access Token）
    Passport::tokensExpireIn(now()->addSeconds(3600));
}
```

**■CORS設定（要確認）**<br>
参考 : [x](https://qiita.com/okmt_okmt_/items/f70c7552b0ecba3375f6)<br>
`config/cors.php`
```shell
# 'paths' => ['api/*', 'sanctum/csrf-cookie'],
'paths' => ['api/*', 'sanctum/csrf-cookie', 'oauth/token/*'],
```

**■Controller**<br>
Password Grantの場合
```shell
# まずはクライアントを作成
php artisan passport:client --password
```
```php
use Illuminate\Support\Facades\Auth;

public function store(Request $request)
{
    // Auth::attempt ユーザテーブルでログイン認証（email, password）
    // 早期リターン
    if (!Auth::attempt($credentials)) {
        // ログイン失敗。
    }

    $user = Auth::user();

    // トークン作成（スコープなし）
    $tokenResult = $user->createToken('Personal Access Token');

    $token = $tokenResult->token;
    $token->save();

    return response()->json([
        'access_token' => $tokenResult->accessToken,
        'token_type' => 'Bearer',
        'expires_in' => $tokenResult->token->expires_at->diffInSeconds(now()),
        'refresh_token' => $tokenResult->token->id,
    ]);
}
```

<br>


# Fortify（フォーティファイ）
フロントエンドに依存しないバックエンド認証。<br>
強み : あらゆる実装を簡単にカスタムできる。<br>
ログイン、登録、パスワードリセット、メール認証。<br>
ルートとコントローラーを提供するだけ。<br>
ヘッドレス認証ライブラリである。<br>
★ログイン実施回数の制限<br>

Laravel9に導入してみた。 https://qiita.com/MS-0610/items/d86c0936b4b06aedc759<br>
ベテランのおすすめ「Fortifyをカスタムして使うのが一番。」<br>
ベテランのおすすめ「自分が今から使うならFortify。」<br>

**■導入**<br>
```shell
cd [Laravelプロジェクト]

# インストール fortify
composer require laravel/fortify
php artisan fortify:install

# 関連ファイルを作成
php artisan vendor:publish --provider="Laravel\Fortify\FortifyServiceProvider"

php artisan migrate
```

**■（必須）使用機能の有効化（無効化）**<br>
`config/fortify.php`<br>
使う機能のみを有効化することができる仕組みがあります。<br>
JetStreamを使用しない場合は「registration」「resetPasswords」「emailVerification」のみ有効にすること。<br>
```php
    'features' => [
        Features::registration(),
        Features::resetPasswords(),
        Features::emailVerification()
        //Features::updateProfileInformation(),
        //Features::updatePasswords(),
        //Features::twoFactorAuthentication([
        //    'confirm' => true,
        //    'confirmPassword' => true,
        //    // 'window' => 0,
        //]),
    ],
```

**■ビュー用のルーティングを無効化する**<br>
`config/fortify.php`<br>
`'views' => false,`<br>
※無効化すると/loginがGETサポートしなくなる。<br>

**■マイグレーション**<br>
`create_users_table.php`<br>
自動で作成される。<br>

**■（必須）サービスプロバイダ登録**<br>
`config/app.php`<br>
```php
'providers' => [
	…
	App\Providers\FortifyServiceProvider::class,	// 追加
],
```

ルーティング : `app/Providers/RouteServiceProvider.php`<br>

**■View**<br>
公式ドキュメントや公式のソースから `resources/views/auth/…` に作成したい意図を感じる。<br>

```
memo: 作成しなければならない画面
ログイン前
・ユーザ登録画面 resources/views/auth/register.blade.php
・ログイン画面 resources/views/auth/login.blade.php
・パスワードリセット申請画面 resources/views/auth/forgot-password.blade.php
・パスワードリセット画面 resources/views/auth/reset-password.blade.php

ログイン後
・パスワード変更画面 resources/views/profile/password.blade.php
・プロフィール変更画面 resources/views/profile/edit.blade.php
・2要素認証QRコード表示画面 resources/views/auth/two-factor-authentication.blade.php
・2要素認証用パスワード再入力画面 resources/views/auth/confirm-password.blade.php
・2要素認証コード入力画面 resources/views/auth/two-factor-challenge.blade.php
```

<br>

# Jetstream
スターターキット。<br>
ログイン、登録、メール認証、二要素認証、セッション管理、チーム管理。<br>
`Tailwind` を使用した設計。<br>
オプションでAPIサポート（`Laravel Sanctum`）。<br>
オプションで2つのフロントエンドスタックを選択する。（`Livewire` `Inertia.js`）<br>

<br>