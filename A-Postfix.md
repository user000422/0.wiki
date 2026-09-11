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
myhostname = ホスト名をFQDNで設定 Dockerの場合はコンテナID
mydomain = myhostnameが適切に設定されていれば不要
myorigin =
inet_interfaces =
inet_protocols =
```

<br>

**■SMTP設定**<br>
`/etc/postfix/master.cf`<br>

<br>

■テスト送信
```shell
sendmail sample@gmail.com <<EOF
Subject: Send test
From: sample@gmail.com
本文
Postfix Success.
EOF
```
<br>

## 自動起動

```shell
systemctl enable postfix
```
<br>

## 応用
**■ 先頭に「-」の付くアドレス宛へ送信許可**<br>
main.cfに下記を追加し、再起動。<br>
```shell
allow_min_user = yes
```

<br>
