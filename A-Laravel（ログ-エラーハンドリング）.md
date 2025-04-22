# ログ（logs/laravel.log）
標準の設定では`storage/log/laravel.log`に出力される。<br>
デフォルトではローテーションされない。（同じファイルに出力され続ける）<br>

<br>

# ログ（カスタム）
設定ファイル `config/logging.php`<br>

Controller<br>
```php
use Illuminate\Support\Facades\Log;

public function index(Request $request)
{
    // 単純なログ出力の場合
    \Log::info('Authorization code:', ['code' => $request->code]);
    \Log::debug('message', ['name' => $name]);

    // バインド
    Log::info('Showing the user profile for user: {id}', ['id' => $id]);
}
```

**■ログカスタム**<br>
`config/logging.php`
```php
'channels' => [
    'stack' => [
        // 割愛
    ],
    // 追加
    'sample' => [
        'driver' => 'custom',
        'via' => App\Logging\CreateCustom1Logger::class,
        'path' => storage_path('logs/sample.log'),
        'level' => 'debug', 
        'days' => 14,   
    ],
```
`app/Logging/SampleLogger.php` を作成
```php
public function __invoke(array $config)
{
    //
}
```


Laravel8からは

<br>

<br>

# エラーハンドリング
**■例外処理が必要なパターン**<br>
「DB連携」「API連携」「認証」「バリデーション」「ファイルアップロード」「システムクリティカルエラー」<br>

`.env`
```shell
# エラー内容をブラウザに出力
# 本番環境では「false」にすること
APP_DEBUG=true
```

**■Try**<br>
【要確認】「Throwable」はPHP7から登場。すべてのエラーを補足。<br>
```php
try {
    // 処理

    // エラーを発生させる
    throw new \Exception("エラーだよ");
} catch (Throwable $e) {
    // エラー
    \Log::error($e); // エラー内容すべて出力
    \Log::error($e->getMessage()); // 簡単なエラーメッセージのみ出力
}
```


<br>
