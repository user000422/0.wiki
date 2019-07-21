<b>日本語化のため my.ini 書き換え</b><br>
`[mysqld]` 最後の行付近 `#character_set_server=utf8` の先頭 `#` 削除<br>
`[client]` 最後の行に `default-character-set=utf8`追加<br>
`[mysqldump]` 最後の行に `default-character-set=utf8`追加<br>
`[mysql]` 最後の行に `default-character-set=utf8`追加<br>