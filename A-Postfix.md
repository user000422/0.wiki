# 概要
sendmailが最も古参だが、設定が複雑かつ動作が遅いためpostfix優勢。<br>

<br>

# 導入
```shell
dnf install postfix
```

<br>

# 操作
```shell
# ステータス確認
postfix status

# 起動
postfix start

# 再起動
postfix reload
```

<br>

# 設定
**■基本設定**<br>
`/etc/postfix/main.cf`<br>
```shell
# 必須のパラメータ
myhostname =
mydomain =
myorigin =
inet_interfaces =
inet_protocols =
```

<br>

**■SMTP設定**<br>
`/etc/postfix/master.cf`<br>

<br>
