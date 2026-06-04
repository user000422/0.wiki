## 概要
リリース時にキャッシュをクリアし、再構築する運用は一般的。<br>

<br>

## コマンド
```shell
# キャッシュ（blade）
# ※下記操作後、必ず「chown -R [アプリ実行ユーザ]:[アプリ実行グループ] storage/framework/views」を実行すること
php artisan view:cache # キャッシュを使用
php artisan view:clear # キャッシュをクリア

# キャッシュ（config .env）
# .envの設定を更新
# .envの読み込みを高速化
php artisan config:cache # キャッシュを使用
php artisan config:clear # キャッシュをクリア

# キャッシュ（routes）
php artisan route:cache # キャッシュを使用
php artisan route:clear # キャッシュをクリア

# キャッシュ（アプリケーション）
php artisan cache:clear # キャッシュをクリア

php artisan optimize:clear
```
<br>