# 概要
IPA 安全なウェブサイトの作り方 https://www.ipa.go.jp/security/vuln/websecurity/about.html<br>

<br>

# ファイアウォール
解説サイト: https://www.itmanage.co.jp/column/firewall/<br>

| 種別 | 説明 |
| --- | --- |
| パケットフィルタリング型 | 一般的。通信をパケット単位で解析して通過させるか判断。 |
| アプリケーションゲートウェイ型 | プロトコルごとに解析して通過させるか判断。 |
| サーキットレベルゲートウェイ型 | パケットフィルタリングの進化版。 |

**フィルタリング機能**<br>
発信元や通信情報をもとに不正か否かを判断し、許可したもののみをアクセスさせる。<br>

<br>

# 使用禁止ユーザID・パスワード
```
admin
administrator
root
test

password
admin
admin123
test
root
abc123
```

<br>

## ログイン失敗メッセージを統一すること
推測できるため。<br>
×: 「メールアドレスが存在しません」and「パスワードが違います」<br>
○: 「ログイン情報が正しくありません」<br>

<br>
