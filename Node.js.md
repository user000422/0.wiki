# 概要
**■バージョンについて**<br>
奇数偶数で明確な役割がある。<br>
開発や本番環境での運用であれば偶数バージョンを選択する。<br>
偶数バージョンは長期的なサポートが保証されている。<br>

<br>

# 導入
**■RHEL**
```shell
# モジュールを有効にする
dnf module enable nodejs:20

# インストール
dnf install nodejs

# バージョン確認
node -v
```

<br>

■Laravel + docker + npm<br>
vite.config.js
```js
export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
    // ↓これを追加
    server: {
        host: '127.0.0.1'
    }
});
```

<br>

# 動作（開発環境）
```shell
# 起動（ビルドしてたらわざわざ起動はいらない）
npm run dev
```
<br>

# リリース
```shell
# ビルド
# 本番環境はこれを実行 開発環境でもよい
npm run build
```

<br>
