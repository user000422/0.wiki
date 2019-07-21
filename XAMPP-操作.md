<b>mysql が start 押しても すぐ stop に なる</b><br>
`xampp` -> `mysql` -> `bin` -> `my.ini`<br>
`port = 3306` を `port = 3308` に書き換える（2箇所ある）

<b>日本語化のため my.ini 書き換え</b><br>
`[mysqld]` 最後の行付近<br>
`#init-connect=\'SET NAMES utf8\'` の先頭 `#` と `/` 削除<br>
`#collation_server=utf8_unicode_ci` の先頭 `#` 削除<br>
`#character_set_server=utf8` の先頭 `#` 削除<br>
`#skip-character-set-client-handshake` の先頭 `#` 削除<br>
`#character_sets-dir="C:/xampp/mysql/share/charsets"` の先頭 `#` 削除<br>

`[client]` 最後の行に `default-character-set=utf8`追加<br>
`[mysqldump]` 最後の行に `default-character-set=utf8`追加<br>
`[mysql]` 最後の行に `default-character-set=utf8`追加<br>