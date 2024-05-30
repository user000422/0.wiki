# 設計思想
laravel-best-practices: https://github.com/alexeymezenin/laravel-best-practices/blob/master/japanese.md<br>
LaravelでどのようにrouteとControllerを設計するかの一つの解としてはRESTにしたがって構築するのが良いとされています。<br>
バリデーションはコントローラで行わずフォームリクエストを使用すること。<br>
サービスクラスの運用ルールはある程度決めた方がよい。何でもかんでも詰め込めるから危険。<br>
クエリビルダや生のSQLクエリよりもEloquentを優先して使い、配列よりもコレクションを優先する。<br>
<br>

# guzzle（外部APIと連携）
```shell
# インストール（guzzle）
composer require guzzlehttp/guzzle
```
```php
// Controller
use GuzzleHttp\Client; // 名前空間必須

// GET
public function index()
{
  $base_url = 'http://example.com';
}
```

<br>

# REST API
```shell
# REST用Controller作成
# CRUDがデフォルトで記載されたControllerが作成される これを利用する
php artisan make:controller SampleController --resource
```

```php
# ルーティングも1行で対応可能
Route::resource('sample', SampleController::class);
```
<br>

# CI/CD
deployerを手動で使えるようにする。<br>
GitHub Actions。<br>
<br>

# パフォーマンス改善
LaravelおよびPHPのバージョンを最新にすること。<br>

<br>
