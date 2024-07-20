# ログ
標準の設定では`storage/log/laravel.log`に出力される。<br>
設定ファイル `config/logging.php`<br>

Controller<br>
```php
// 単純なログ出力の場合
\Log::info('Authorization code:', ['code' => $request->code]);
\Log::debug('message', ['name' => $name]);
```

Laravel8からは

<br>

<br>

# エラーハンドリング

`.env`
```shell
# エラー内容をブラウザに出力
# 本番環境では「false」にすること
APP_DEBUG=true
```


<br>
