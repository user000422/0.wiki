# Linux
■OpenDKIMの設定ファイル<br>
`/etc/opendkim.conf`<br>

```
# 導入
dnf install opendkim

# ディレクトリ作成
mkdir /etc/opendkim/keys/sample.co.jp
chmod 700 /etc/opendkim/keys/sample.co.jp

# 鍵の作成
-b 鍵長は「2048」確定。
-s セレクタ（鍵ファイル名になる）
cd /etc/opendkim/keys/sample.co.jp
opendkim-genkey -b 2048 -d sample.co.jp -s 2026
```