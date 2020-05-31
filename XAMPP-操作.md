Q.`MySQL`をstartできない<br>
A.すでに起動していると失敗するので`MySQL`を停止する<br>

**MySQL停止コマンド**<br>
`> net stop mysql80` … 後ろの数字はMySQLのバージョン<br>
※管理者としてコマンドプロンプトを起動する必要がある<br>

**日本語化のため my.ini 書き換え**<br>
`[mysqld]` 最後の行付近 `#character_set_server=utf8` の先頭 `#` 削除<br>
`[client]` 最後の行に `default-character-set=utf8`追加<br>
`[mysqldump]` 最後の行に `default-character-set=utf8`追加<br>
`[mysql]` 最後の行に `default-character-set=utf8`追加<br>

<b>（旧書き込みうまく行かなかった）パスワードの設定</b><br>
`mysql -u root` もしくは `mysql -u root -p` -> `mysql` で入る<br>
`set password=password('ここに新しいパスワード記述');` で完了<br>

**MariaDB 管理者パスワード設定**<br>
コマンドプロンプトで C:\xampp\mysql\bin に移動<br>
`mysqladmin -u root password` 入力<br>
パスワード設定<br>

<b>phpMyAdminの設定</b><br>
phpMyAdminへのアクセス方法<br>
`xamppコントロールパネル` -> `MySQL`列の`Admin`ボタン押下<br>

phpMyAdminのパスワードを設定<br>
`C:/xampp/phpMyAdmin` -> `config.inc.php`<br>
`$cfg['Servers'][$i]['password'] = '';` の部分を書き換える<br>
`$cfg['Servers'][$i]['password'] = 'rootアカウントのパスワードを記述';`<br>