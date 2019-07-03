<b>・ログイン</b> `mysql -u root -p` <br>
<b>・データベース一覧を表示する</b> `show databases;` <br>
<b>・新しくデータベースを作成する</b> `create database データベース名;` <br>
<b>・データベースの削除</b> `drop database データベース名;` <br>
<b>・使用するデータベースを決定する</b> `use データベース名;` <br>
<br>

<b>・テーブル一覧を表示する</b> `show tables;` ･･･ テーブルが存在しない場合は「Empty set」と表示される。

<b>・テーブルを作成する</b>
```sql
create table テーブル名(
　フィールド1 データ型,
　フィールド2 データ型,
　･･････
　);
```

<b>・テーブル定義を確認する</b> `desc テーブル名;` <br>
<b>・テーブルの削除</b> `drop table テーブル名;` <br>
<br>
<b>・テーブルにデータを登録する</b>
```sql
　insert into テーブル名(
　フィールド1,フィールド2,フィールド3,･･･)
　values(
　フィールド1のデータ,フィールド2のデータ,フィールド3のデータ,･･･
　);
```

■テーブルのデータを更新する<br>
「update テーブル名 set フィールド名=値 where 条件句;」<br>
例）id が 1 のポイントのデータを 100 に更新する。<br>
「update テーブル名 set point=100 where id=1;」

■テーブルのデータを削除する<br>
「delete from テーブル名 where 条件句;」<br>
例）point が 60 未満のデータを削除する。<br>
「delete from テーブル名 where point<60;」<br>
例）指定したテーブルのデータを全て削除する。<br>
「delete from テーブル名;」　･･･　「drop」と違いテーブルそのものは削除されず残る。

■テーブルの構造を変更する<br>
・フィールド1の後に新フィールドを追加する<br>
「alter table テーブル名 add 新フィールド名 after フィールド名1;」<br>
・フィールド1の名称を新フィールド名に変更する<br>
「alter table テーブル名 change フィールド1 新フィールド;」<br>
・既存フィールドにオプションを追加する（primary key等）<br>
「alter table テーブル名 add オプション名(フィールド名);」<br>
・既存フィールドにオプションを追加する（auto_increment等）<br>
「alter table テーブル名 change フィールド名 フィールド名 データ型 not null オプション名;」<br>
・フィールドオプションを削除する<br>
「alter table テーブル名 drop オプション名」

■テーブル結合　･･･　select後に「*」も使えます。<br>
・内部結合<br>
例）テーブルAのフィールド2とテーブルBのフィールド2 が一致する テーブルAのフィールド1とテーブルBのフィールド2を結合表示<br>
「select テーブルA.フィールド1,テーブルB.フィールド1<br>
　from テーブルA join テーブルB<br>
　on テーブルA.フィールド2 = テーブルB.フィールド2;」<br>
・外部結合（左）<br>
「select テーブルA.フィールド1,テーブルB.フィールド1<br>
　from テーブルA left join テーブルB<br>
　on テーブルA.フィールド2 = テーブルB.フィールド2;」<br>
「select * from テーブルA left join テーブルB<br>
　on テーブルA.フィールド1 = テーブルB.フィールド2;」