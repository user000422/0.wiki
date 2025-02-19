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

<br>
