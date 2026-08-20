## 実例
KDDI: サードパーティー制ライブラリの脆弱性を狙われた。<br>
アスクル: 多要素認証を入れていなかった管理認証を突破された。<br>

<br>

ドキュメントルートの「.env」系統は確実に狙われる。<br>
検索機能等のクエリにインジェクション仕込まれる。<br>

## アクセス
```shell
/.env
/docker-compose.yml
/composer.json
/storage/logs/laravel.log
/api/関連
```