# 概要
ユーティリティファーストのCSSフレームワーク<br>

| ver | 公開 |
| --- | --- |
| 3 | xxxx/xx |
| 4 | 2024/03 |

**■Ver4**<br>
「tailwind.config.js」は不要に。<br>
改善点: https://zenn.dev/miz_dev/articles/tailwind-css-v4<br>

<br>

# 導入（Laravel）

```shell
# Node.js 関連
dnf module enable nodejs:20
dnf install nodejs

# インストール
npm install tailwindcss @tailwindcss/vite
```
<br>

`resources/css/app.css`
```css
@import "tailwindcss";
@source "../views";
```

`package.json`
```js
{
    "private": true,
    "type": "module",
    "scripts": {
        "build": "vite build",
        "dev": "vite"
    },
    "devDependencies": {
        "autoprefixer": "^10.4.20",
        "axios": "^1.7.4",
        "concurrently": "^9.0.1",
        "laravel-vite-plugin": "^1.2.0",
        "vite": "^6.0.11"
    },
    "dependencies": {
        "@tailwindcss/vite": "^4.0.7",
        "tailwindcss": "^4.0.7"
    }
}
```

<br>
