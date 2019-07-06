<b>雛形</b><br>
```sql
set names utf8;
set foreign_key_checks = 0;
```
<br>

<b>データベースを削除 , 作成 , 選択</b><br>
`drop database データベース名 ;` ･･･ データベースを削除<br>
`create database データベース名 ;` ･･･ データベースを作成<br>
`use データベース名 ;` ･･･ 使用するデータベースを選択<br>
`drop database if exists データベース名 ;` …
<br>

<b>テーブルを作成</b><br>
`create table テーブル名 ( ･･･ );` ･･･ テーブルを作成<br>
テーブル名は複数形で `---s`<br>
```sql
create table blueteam(
　id int, -- id を 整数型の int で作成
　password varchar(16), -- password を 文字列16文字以下の varchar(16) で作成
　type int DEFAULT 1 -- type の 初期値（指定されない場合のデフォルト値）設定
);
```
<br>

`id int primary key not null auto_increment` … ID連番のテンプレート<br>

<b>テーブルへデータを挿入</b><br>
`INSERT INTO テーブル名 ( データA, データB ) VALUES(A挿入データ, B挿入データ) ;`<br>
```sql
INSERT INTO blueteam(id, password) VALUES(1, "123");
```