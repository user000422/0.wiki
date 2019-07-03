「*」･･･は全てを意味します。<br>
<br>
■テーブルのデータを検索<br>
「select * from テーブル名;」

■フィールド指定して検索<br>
「select フィールド名 from テーブル名;」･･･「,」で区切って複数の列指定も可。

■条件つき検索<br>
「select フィールド名 from テーブル名 where 条件」<br>
<br>
例 ）pointが80以上のデータ<br>
「select * from テーブル名 where point>=80;」<br>
例 ）pointが60以上かつ80以下のデータ<br>
「select * from テーブル名 where point between 60 and 80;」<br>
例 ）team が red , green なデータ<br>
「select * from テーブル名 where team in ('red','green');」<br>
例 ）名前の最初がTで始まるデータ<br>
「select * from テーブル名 where name like 'T%';」<br>
<br>
■並び替え<br>
・昇順　　　「select * from テーブル名 order by 基準フィールド;」<br>
・降順　　　「select * from テーブル名 order by 基準フィールド desc;」<br>
・件数指定　「select * from テーブル名 limit 件数;」

■集計<br>
・件数　「select count(*) from テーブル名;」<br>
・最高値「select max(フィールド名) from テーブル名;」<br>
・合計値「select sum(フィールド名) from テーブル名;」<br>
・平均値「select avg(フィールド名) from テーブル名;」<br>