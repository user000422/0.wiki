Movable TypeのAPIをさわってみたよ　https://qiita.com/imai3/items/598e7df6a202d1c02002<br>
認証はRESTにする必要はない。MVCで。<br>
トランザクションを忘れるな<br>

# 概要
公式ドキュメント https://laravel.com/docs/11.x<br>

Laravel バージョン https://laravelversions.com/ja<br>
| Laravel | PHP | セキュリティサポート | 備考 |
| ---- | ---- | ---- | ---- |
| 9 | 8.0以降 | 2024/02 | サポート終了 |
| 10 | 8.1以降 | 2025/02 | |
| 11 | 8.2以降 | 2026/02 | |
<br>

変数はキャメルケース `$userName`<br>

Laravel標準のアーキテクチャ : https://note.com/kurogoma939/n/n6623d7002690<br>

**■勉強**<br>
次に購入する参考書「PHPフレームワーク Laravel Webアプリケーション開発 バージョン8.x対応」<br>
勉強メモ … 2024/04/09 … ビューコンポーザの章P107周辺を少し飛ばした、ミドルウェアの手前で保留しORMへ<br>

学習コストは低い。実行速度は遅い。<br>

**■経験者談**<br>
書くのはほとんど `View` と `Controller`<br>

**■構成例**<br>
（きれいに作られたCRM） https://github.com/monicahq/monica<br>
（よくできてる）https://github.com/nirav-gajera/laravel-crud-using-repository<br>
（開発時によく使うコマンド一覧）https://dev.to/ericchapman/my-beloved-laravel-cheat-sheet-3l73<br>

**■Formファサード廃止について**<br>
Laravel11から廃止。<br>
そもそもLaravel4の機能だった。それを「Collective」で無理やり使用していただけ。<br>

<br>

# 導入
**■RHEL8**
```shell
# 一般的
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
chmod +x /usr/local/bin/composer
cd /var/www/html

# Laravelプロジェクト作成 ver指定記法
# カレントディレクトリにプロジェクトのディレクトリが作成される（配下にLaravelディレクトリ一式）
composer create-project "laravel/laravel=10.*" sample-app
```

<br>

# ディレクトリ解説（どのプロジェクトでも共通）
アプリケーションを公開する場合は`public`をドキュメントルートにすること。<br>
| ディレクトリ名 | 説明 |
| --- | --- |
| app | ★ アプリのプログラム `Controller` `Model` 開発したソースを格納 |
| bootstrap | アプリ実行時に最初に行われるプログラム 基本的に変更しない |
| config | 設定関連 |
| database | DB関連 |
| public | 外部公開用 `JavaScript` `css` `画像` ドキュメントルート |
| resources | ★ コンパイル前の外部公開用 `html（テンプレート）` `JavaScript` `× css` `画像` |
| routes | ★ ルート関連 `web.php` |
| storage | ファイル保存 `logs` エラーログ |
| tests | `PHPUnit` |
| vendor | Laravelの機能 基本手動では変更しない？ |

| Path | 説明 |
| --- | --- |
| .env | 環境変数 |
| app/Http | ★ アプリのプログラム `Controllers` `Requests` `Middleware` |
| resources/views | ★ テンプレート |
| storage/logs/laravel.log | ログ |
| config/database.php | DB設定 |
| config/logging.php | ログ設定 |
| config/app.php | サービスプロバイダ登録 |
| public/img | 表示用画像格納 |
| public/css | css |

<br>

# artisan command（アーティザン）
```shell
# Laravelバージョン確認
php artisan -V

# Laravel 起動
php artisan serve
php artisan serve --port=8080  # ポート指定（指定なしの場合は 8000）

# ルート（ルーティング）一覧を表示
php artisan route:list
```
```shell
# アプリケーションのディレクトリでコマンドを実行すること

# make:provider コントローラーを作成
php artisan make:controller SampleController
php artisan make:controller Sample/SampleController  # ディレクトリ指定の場合
php artisan make:controller Sample/SampleController --api  # API用コントローラー

# make:model モデルを作成
php artisan make:model SampleTable

# make:request リクエストを作成
php artisan make:request SampleRequest

# make:middleware ミドルウェアを作成
php artisan make:middleware SampleMiddleware

# make:provider サービスプロバイダを作成
php artisan make:provider SampleServiceProvider
```

<br>

# ルーティング
| ファイル | 用途 | 説明 |
| --- | --- | --- |
| web.php | ブラウザ | 基本はこちら |
| api.php | API | パスの先頭に`api/`が自動付与される。 |

特定のアドレスにアクセスした際にどの処理を実行するか割り当てる。<br>
Webアプリケーションのルート定義は `routes/web.php` で行う。<br>
laravelのバージョンにより記述が異なる。（Laravel7構文 `Route::get('/', 'SampleController@index'`）<br>

```php
// Use宣言 使用するClassのパスを設定（Laravel 8）
use App\Http\Controllers\SampleController; // useも指定しなければならない

// 基本型 : HTTPメソッド URL, [コントローラー::class, 'メソッド名']
Route::get('/sample', [SampleController::class, 'index']);

// ルートパラメータを渡す（アクションメソッドの引数をテンプレートへ渡す）
Route::get('/sample/{sample_data?}', [SampleController::class, 'index']);

// ビュールート viewのみ返す場合 第二引数のviewパスは`resources/views`以降
Route::view('/sample', 'sample');

// redirect
Route::redirect('/old-url', '/new-url');
```
<br>

# コントローラー
artisanで作成すること。<br>
基本的には「リクエストパラメータ取得」「サービスクラス呼び出し」「return」の3つ以外は記述しない。<br>

リクエストはクエリーから取得 URL例）` http://localhost:8000/sample?id=hoge `<br>

```php
// サービスの呼び出し
use App\Services\SampleService;

class SampleController extends Controller
{
  // 基本型
  public function index(Request $request, SampleService $service)
  {
    // 1.HTTPリクエストの値を取得
    $sample_name = $request->input('input_name');

    // 2.ビジネスロジックの実行
    $result = $service->sampleTasks($sample_name);

    // 3.返却
    return view('sample.index');
  };

  public function sample(Request $request)
  {
    // input: request値を取得。デフォルト値の設定も可能。
    $sample_name = $request->input('input_name');
    // all: request値を全て取得。
    $sample_input = $request->all();

    // redirect URL:https://sample-domain/sample
    return redirect('sample');
  };

  // 引数に「Request $request」、「Response $response」を指定するだけでインスタンスが利用できる
  public function index(Request $request, Response $response) { /* return */ };
}
```
<br>

**viewメソッド** … アクションメソッドからテンプレートを呼び出す
```php
// 第一引数: [テンプレートフォルダパス].[テンプレートファイル名]
// テンプレートフォルダパスは「resources/views」がカレント
return view('sample.index');

// 第二引数: 連想配列
return view('sample.index', $data);
```
<br>



# サービスクラス
一般的に `App\Services` に作成する。<br>
ビジネスロジックを扱う。コントローラーからビジネスロジックを切り離す目的。<br>
ユーザー側から見たときの処理の内容（記事の登録、記事の更新など）を基準にServiceクラスを作成し処理を整理すると、どこに何の処理を記述すればいいかが明確で、コードも追いやすくなります。<br>
一般的な命名`CreateArticleService`<br>

```php
<?php

namespace App\Services;

class UserService
{
    public function sample()
    {
        //
    }
}
```

<br>

# Request（フォームリクエストバリデーション）
Controllerからバリデーション処理を分離（カプセル化する）目的。<br>
バリデーションチェックを行う。<br>
Controllerから呼び出される。<br>
デフォルト状態で失敗すると403で直前の画面にリダイレクト。<br>
```php
public function authorize(): bool
{
    return true; // falseのままで使用するとエラー
}
public function rules()
{
    // required : 入力必須, nullable : 入力任意
    // numeric : 数字
    // max:num : 最大桁数
    // between:num_min,num_max : 桁数範囲指定
    return [
        'name' => 'required|max:16',
        'age'  => 'numeric|between:0,120',
        'name' => 'required|string|confirmed|min:8',
    ];
}

// エラーメッセージをカスタムする場合は「messages」をオーバーライド
public function messages()
{
    return [
        'name.required' => '名前を入力してください。'
    ];
}

// （要確認）GETクエリパラメータに対応 オーバーライド
public function validationData()
{
    $param = $this->query('param');
    return array_merge($this->all(), compct('param'));
}
```

Controllerにてフォームリクエストバリデーションの呼び出し設定。
```php
use App\Http\Requests\SampleRequest;

public function sample(SampleRequest $request)
{
    // バリデーション済みデータの取得
    $validated = $request->validated();
    $name = $validated['sample-name'];
}
```

viewでエラーメッセージを設定。
```html
<!-- errorディレクティブ -->
@error('name')
<p>{{ $message }}</p> <!-- ここにエラーメッセージ 名称は「message」で固定 -->
@enderror

<!-- old : エラーによるリダイレクト前の入力値を保持する。 -->
<input type="text" value="{{ old('name') }}" name="name">
```

<br>

# Middleware
コントローラーを呼び出す前（後）に割り込んで処理を行う。<br>
`app/http` 内に作成される。<br>
認証済みか否か事前判定のような使い方が一般的？（要確認）<br>
```php
public function handle($request, Closure $next)
{
  return $next($request);
}
```

**■登録**<br>
`app/Http/Kernel.php`
```php
// 個別ミドルウェア 短縮キーの設定も可
protected $routeMiddleware = [
    'sample' => \App\Http\Middleware\Sample::class,
];
```

**■Middlewareを使用するルートの指定**<br>
`web.php` に設定。<br>
```php
// 名前空間の設定
use App\Http\Middleware\Authenticate;

// 対象のルートにメソッドチェーンで設定
Route::get('/sample', [SampleController::class, 'index'])
->middleware(Authenticate::class);

// 複数設定の場合
Route::get('/sample', [SampleController::class, 'index'])
->middleware([Authenticate::class, Second::class]);
```

<br>

# ログ
```php
\Log::info('Authorization code:', ['code' => $request->code]);
```

<br>
