# 導入
```shell
dnf install postfix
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
