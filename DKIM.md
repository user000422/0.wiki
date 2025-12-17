# Linux
```
# 導入
dnf install opendkim

# ディレクトリ作成
mkdir /etc/opendkim/keys/sample.co.jp
chmod 700 /etc/opendkim/keys/sample.co.jp

# 鍵の作成
-s 鍵長は「2048」確定。
cd /etc/opendkim/keys/sample.co.jp
opendkim-genkey -b 2048 -d sample.co.jp -s 2026
```