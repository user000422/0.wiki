# ログ
```php
\Log::info('Authorization code:', ['code' => $request->code]);
\Log::debug('message', ['name' => $name]);
```

Laravel8からは

<br>

# エラーハンドリング

`.env`
```shell
# エラー内容をブラウザに出力
# 本番環境では「false」にすること
APP_DEBUG=true
```


<br>
