# 基本情報
キャッシュの関係でenvの設定値を直接プログラムで使用するのは非推奨。（configを経由すること）<br>

<br>


**■変更反映**<br>
`php artisan config:clear`<br>

```
色々勉強してまとめること。

https://laravel.com/docs/13.x/configuration

https://zenn.dev/oz006/articles/df348297791aae
```

```shell
# ■ DB
# Oracleの場合

DB_CONNECTION=oracle
DB_HOST=xx.xx.xx.xx
DB_PORT=1521

# DBサービス名
DB_SERVICE_NAME=SAMPLE_DB

# xxx
DB_DATABASE=CHARLE_EMPLEXEMEC

# スキーマ
DB_USERNAME=SAMPLE_S
DB_PASSWORD=PASSWORD1234

DB_CHARSET=AL32UTF8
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