<b>mysql が start 押しても すぐ stop に なる</b><br>
`xampp` -> `mysql` -> `bin` -> `my.ini`<br>
`port = 3306` を `port = 3308` に書き換える（2箇所ある）

<b>日本語化のため my.ini 書き換え</b><br>
`[client]` 最後の行に `default-character-set=utf8`追加<br>
`[mysqldump]` 最後の行に `default-character-set=utf8`追加<br>
`[mysql]` 最後の行に `default-character-set=utf8`追加<br>