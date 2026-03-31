# 基本情報
キャッシュの関係でenvの設定値を直接プログラムで使用するのは非推奨。<br>

<br>


**■変更反映**<br>
`php artisan config:clear`<br>

```
色々勉強してまとめること。

https://laravel.com/docs/13.x/configuration

https://zenn.dev/oz006/articles/df348297791aae
```

```shell
# セッション（記載中）
SESSION_DRIVER=file

# セッション Cookieを「HTTPS」通信でしか送らない設定
# HTTP経路があるとその経路でエラー
SESSION_SECURE_COOKIE=true

# セッション JavaScriptからそのセッションCookieを読めなくする設定
SESSION_HTTP_ONLY=true

SESSION_SAME_SITE=lax
SESSION_EXPIRE_ON_CLOSE=true
```