# 概要
IPA 安全なウェブサイトの作り方 https://www.ipa.go.jp/security/vuln/websecurity/about.html<br>

<br>

# 一般活動
Webサービスはパスキーや多要素認証で利用すること。（ここを起点に情報を奪取される）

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
