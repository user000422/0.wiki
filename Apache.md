**バーチャルホスト一覧を確認**<br>
```shell
/usr/sbin/httpd -t -D DUMP_VHOSTS
```
<br>


```shell
# 再起動
service httpd restart
```
```shell
# 設定反映（RHEL）
systemctl reload httpd

# 起動（RHEL）
systemctl start httpd
```
<br>

# httpd.conf
```shell
<Directory />
  Require all denied  # 全て拒否
  Require all granted # 全て許可
</Directory>
```
<br>

<br>

# .htaccess
HTTP（HTTPS）接続を制御する（SSHなどは制御しない）<br>

<br>

**URLリダイレクト**<br>
confファイルで「mod_rewrite.so」を読み込ませる必要がある<br>

.htaccess
```shell
RewriteEngine on
RewriteRule from.html to.html
```
<br>