# 概要
学習コストが低い。<br>

| Laravel | PHP | セキュリティサポート |
| ---- | ---- | ---- |
| 8 | 7.3以降 | 2023/01 |
| 9 | 8.0以降 | 2024/02 |
| 10 | 8.1以降 | 2025/02（伸びる可能性有） |
<br>

**■構成例**<br>
（きれいに作られたCRM） https://github.com/monicahq/monica<br>
（素に近い）https://github.com/nirav-gajera/laravel-crud-using-repository<br>

<br>

# 導入
**Composer（PHPパッケージ管理プログラム）を利用する必要がある**<br>
` https://getcomposer.org/ ` > ` Download ` > WindowsInstaller > ` Composer-Setup.exe `<br>

**Laravelインストール**<br>
コマンドプロンプト > コマンド ` composer global require laravel/installer `<br>
環境変数 > ` C:\Users\[ユーザ名]\AppData\Roaming\Composer\vendor\bin `<br>

**Laravelプロジェクト作成**<br>
コマンドプロンプト > コマンド ` cd プロジェクト配置場所 ` > ` laravel new laravelapp `<br>
※laravelappはプロジェクト名

**Laravelプロジェクト起動**<br>
まずcomposerのアップデート > コマンドプロンプト > コマンド ` composer update `<br>
次に暗号化キーを設定 > コマンドプロンプト > コマンド ` cd プロジェクト配置場所\laravelapp ` > ` php artisan key:generate `<br>
コマンドプロンプト > コマンド ` cd プロジェクト配置場所\laravelapp ` > ` php artisan serve `<br>

**接続確認** … ` http://localhost:8000/ `<br>

**XAMPPにデプロイ**<br>
Laravelプロジェクトを配置 ` C:\xampp\htdocs `<br>
アドレス変更のため設定 ` C:\xampp\apache\conf\httpd.conf `<br>
下記を末尾に記述
```
Alias / "/xampp/htdocs/laravelapp/public"

<Directory "/xampp/htdocs/laravelapp/public/">
  Options Indexes FollowSymLinks MultiViews
  AllowOverride all
  Order allow,deny
  Allow from all
</Directory>
```
<br>

# ディレクトリ解説（どのプロジェクトでも共通）
綺麗にまとめた。
| ディレクトリ名 | 説明 |
| --- | --- |
| app | ★ アプリのプログラム `Controller` `Model` 開発したソースを格納 |
| bootstrap | アプリ実行時に最初に行われるプログラム 基本的に変更しない |
| config | 設定関連 |
| database | DB関連 |
| public | 外部公開用 `JavaScript` `css` `画像` |
| resources | ★ コンパイル前の外部公開用 `html（テンプレート）` `JavaScript` `css` `画像` |
| routes | ★ ルート関連 `web.php` |
| storage | ファイル保存 `logs` エラーログ |
| tests | `PHPUnit` |
| vendor | Laravelの機能 基本手動では変更しない？ |

| ディレクトリ名 | 説明 |
| --- | --- |
| app/Http | ★ アプリのプログラム `Controllers` `Requests` |
| | |

<br>

# ルーティング
特定のアドレスにアクセスした際にどの処理を実行するか割り当てる。<br>
「web.php」以外は使用しない。<br>
Webサービスでは基本的に「web.php」にルートを定義します。（現役エンジニアより）<br>
routesフォルダパス ` laravelプロジェクト\routes `<br>
web.php … 一般的なルーティング<br>
laravelのバージョンによりルーティングの記述が異なる<br>
` Route::get(アドレス, 呼び出すコントロールとアクション); `
```php
// 基本型（Laravel 7 以前）
Route::get('/', 'SampleController@index');

// 基本型（Laravel 8）
use App\Http\Controllers\SampleController; // useも指定しなければならない
Route::get('/', [SampleController::class, 'index']);

// ルートパラメータを渡す（アクションメソッドの引数をテンプレートへ渡す）
Route::get('sample/{sample_data?}', [SampleController::class, 'index']);
```
<br>

## 【MVC】MVC
`ルーティング` > `コントローラー` > `テンプレート`<br>

## 【MVC】コントローラー  … モデルとビューを制御
**コマンドプロンプトでコントローラ（スクリプトファイル）を作成**<br>
移動 ` cd プロジェクト配置場所\プロジェクト名 `<br>
作成 ` php artisan make:controller SampleController `<br>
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

  // 引数に「Request $request」、「Response $response」を指定するだけでインスタンスが利用できる
  public function index(Request $request, Response $response) { /* return */ };
}
```
<br>

**viewメソッド** … アクションメソッドからテンプレートを呼び出す
```php
// 第一引数（テンプレート名 + ファイル名）
return view('sample.index');

// 第一引数（テンプレート名 + ファイル名）、第二引数（連想配列）
return view('sample.index', $data);
```
<br>

## 【MVC】ビュー  … 画面表示
**Laravelのビュー基本** … `テンプレート` > `レンダリング` > `表示（クライアント）`<br>

**テンプレートファイルを作成**<br>
テンプレートフォルダパス … ` resources\views `<br>
テンプレートは、コントロールフォルダを作成し、コントロールごとに分けるのが一般的<br>

**ルーティング**<br>
```php
/*-- web.php --*/
Route::get('sample', function() {
  // viewメソッド テンプレートフォルダパスと、テンプレートファイル名を連結
  return view('sample.index');
});
```
<br>

**Blade** … Laravelテンプレートエンジンの1つ<br>
Bladeテンプレートフォルダパス … ` resources\views `<br>
Bladeテンプレートファイル名 … `sample.blade.php` （[名].blade.php）<br>

```php
// 変数をテンプレートに埋め込む
{{$sample}}
```
<br>
