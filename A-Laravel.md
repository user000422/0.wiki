Movable TypeのAPIをさわってみたよ　https://qiita.com/imai3/items/598e7df6a202d1c02002<br>

# 概要
公式ドキュメント https://laravel.com/docs/11.x<br>

Laravel バージョン https://laravelversions.com/ja<br>
| Laravel | PHP | セキュリティサポート | 備考 |
| ---- | ---- | ---- | ---- |
| 9 | 8.0以降 | 2024/02 | サポート終了 |
| 10 | 8.1以降 | 2025/02 | |
| 11 | 8.2以降 | 2026/02 | |
<br>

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
```
```shell
# アプリケーションのディレクトリでコマンドを実行すること

# make:provider コントローラーを作成
php artisan make:controller SampleController
php artisan make:controller Sample/SampleController  # ディレクトリ指定の場合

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
特定のアドレスにアクセスした際にどの処理を実行するか割り当てる。<br>
Webアプリケーションのルート定義は `routes/web.php` で行う。<br>
` routes/web.php ` 以外は使用しない。<br>
laravelのバージョンによりルーティングの記述が異なる<br>

```php
// ※右記はLaravel7構文 Route::get('/', 'SampleController@index');

// 基本型（Laravel 8）
use App\Http\Controllers\SampleController; // useも指定しなければならない

# get URL, [コントローラー::class, 'メソッド名']
Route::get('/', [SampleController::class, 'index']);

// ルートパラメータを渡す（アクションメソッドの引数をテンプレートへ渡す）
Route::get('sample/{sample_data?}', [SampleController::class, 'index']);

// redirect
Route::redirect('/old-url', '/new-url');
```
<br>

# コントローラー
**コマンドプロンプトでコントローラ（スクリプトファイル）を作成**<br>
作成場所 ` プロジェクト配置場所\プロジェクト名\app\http\Controllers `<br>

リクエストはクエリーから取得 URL例）` http://localhost:8000/sample?id=hoge `<br>

```php
// Controllerクラスを継承すること
// クラス名は「xxxController」のように命名すること
class SampleController extends Controller
{
  // アクションメソッド（ルーティングで呼び出されるアクション）基本型
  public function index()
  {
    return view('sample.index');
  };

  public function sample(Request $request)
  {
    // input: request値を取得。デフォルト値の設定も可能。
    $sample_name = $request->input('input_name');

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

# テンプレート（Blade テンプレートエンジン）
**Laravelのビュー基本** … `テンプレート` > `レンダリング` > `表示（クライアント）`<br>

**テンプレートファイルを作成** … ` resources/views/sample/sample_view.php `<br>
テンプレートは、コントロールフォルダを作成し、コントロールごとに分けるのが一般的<br>

Bladeテンプレートファイル命名規約 … `sample.blade.php` （[名].blade.php）<br>
Bladeのインデントはなぜ「半角スペース4つ」なのか。おそらくphpファイルだから…。<br>

継承 … 共通で使用したいテンプレートを継承する機能<br>
セクション … テンプレートページ内の区画（要素）<br>
コンポーネント … さらに部品を独立させたもの ※Ver.7で記述方法が変わった。<br>

```html
<html> <!-- Bladeテンプレート resources/views/sample/sample_view.blade.php -->
<body>

  <!-- 変数をテンプレートに埋め込む（二重かっこで変数名を囲む）-->
  <p>{{$sample}}</p>

  <!-- actionでコントローラーを実行 -->
  <form method="POST" action="/sample_post">
    @csrf <!-- Laravelでは「CSRF対策」が必須のためformには「@csrf」の記述が必ず必要 -->
  </form>

<!-- if ディレクティブ 条件によって表示内容を制御 -->
@if ($sample_color === 'red')
  <p> Hello red </p>
@elseif ($sample_color === 'blue')
  <p> Hello blue </p>
@endif

<!-- for ディレクティブ 繰り返し -->
@foreach ($sample_array as $item)
  <!-- loop 繰り返しディレクティブ用変数 -->
  <!-- loop->index ループ回数を「0」からカウントする -->
@if (9 > $loop->index)
  <p> {{$item}} </p>
@endif
@endforeach

</body>
</html>
```
<br>

```html
<!-- ベースレイアウトの例 views/layouts/app.blade.php -->
<!-- 名称「app.blade.php」は、公式とmonicaで使用されているため確定にしてもよさそう -->
<html>
<head>
  <!-- @yield 指定セクションを埋め込む -->
  <title>@yield('sample_section_name')</title>

  <!-- css public/css ディレクトリを参照する -->
  <link rel="stylesheet" href="{{ asset('css/app.css') }}">
</head>
<body>
</body>
</html>
```

```php
// ベースレイアウトを継承するテンプレート これが個別になる

// @extends ベースレイアウトを継承する
@extends('layouts.sample')

// @section 第1引数:セクション名, 第2引数:設定値
@section('sample_section_name', 'sample_value')

// コンポーネント読み込み x-[コンポーネント名]
<x-sample_component />
```

```html
<!-- コンポーネント views/components/sample_component.blade.php -->
  <p>hello</p>
```
<br>

# マイグレーション
データベースのバージョン管理機能。<br>
マイグレーションスクリプトファイルの場所 `database/migrations`。<br>
手順 : `スクリプトファイル作成` -> `スクリプトファイル編集` -> `マイグレーション`<br>
```shell
# artisan マイグレーションスクリプトファイルの作成（テーブル単位）
# ファイル名規則 : create_{作成したいテーブル名}_table
# テーブル名は複数形であること（Laravel公式）
php artisan make:migration create_samples_table

# マイグレーション + MySQL に必要なパッケージのインストール
dnf install php-pdo
dnf install php-mysql

# artisan マイグレーション実行
php artisan migrate
```

```php
// マイグレーションスクリプトファイル database/migrations/～

// up : テーブル作成
public function up(): void
{
    Schema::create('samples', function (Blueprint $table) {
        $table->bigIncrements('id');
        $table->integer('age');
        $table->string('user_name');
        $table->timestamps(); // カラムが2つ作成「created_at」「updated_at」
    }
}

// down : テーブル削除
public function down(): void
{
        // dropColumn('カラム名')だけでよい
        $table->dropColumn('age');
}
```

<br>

# Eloquent エロクワント
ORM（Object-Relational Mapping）である。<br>
アクティブレコードによるデーター操作の実装です。<br>
他の名前を明示的に指定しない限り、クラス名を複数形の「スネークケース」にしたものが、テーブル名として使用されます。<br>
モデルクラスの命名規則（Laravel公式） : テーブル名は複数形。モデルクラス名は単数系。<br>

**■モデルクラス**
```php
class Sample extends Model
{
    use HasFactory;

    // テーブル名の設定
    protected $table = 'sample';
}
```

**■Controller（DB操作の例）**
```php
use use App\Models\Sample;

public function index()
{
    // all : 全てのレコードを取得
    $result = Sample::all();

    // find : レコードを取得 条件指定（PrimaryKey）
    $result = Sample::find(10);

    // where : レコードを取得 条件指定（自由）
    $result = Sample::where('name', 'Sato')->get();

    // create : レコードを追加
    // Modelに定義（ protected $fillable = ['name']; ）が必須
    $result = Sample::create([
        // カラム => 値
        'name' => 'Sato Taro'
    ]);
}
```

<br>

# サービスクラス
一般的に `App\Services` に作成する。<br>

```php
namespace App\Services;

class SampleService
{
  //
}
```

<br>

# Request（フォームリクエストバリデーション）
Controllerからバリデーション処理を分離（カプセル化する）目的。<br>
バリデーションチェックを行う。<br>
Controllerから呼び出される。<br>
デフォルト状態で失敗すると403で直前の画面にリダイレクト。<br>
```php
// rules バリデーションチェック処理はここに記述
public function rules()
{
    // required : 入力必須, nullable : 入力任意
    // numeric : 数字
    // max:num : 最大桁数
    // between:num_min,num_max : 桁数範囲指定
    return [
        'name' => 'required|max:16',
        'age'  => 'numeric|between:0,120'
    ];
}

// エラーメッセージをカスタムする場合は「messages」をオーバーライド
public function messages()
{
    return [
        'name.required' => '名前を入力してください。'
    ];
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


