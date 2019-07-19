<b>雛形</b>
```sql
set names utf8;
set foreign_key_checks = 0;
```
<br>

<b>データベースを削除 , 作成 , 選択</b>
```sql
drop database if exists データベース名 ; -- データベースを削除
create database if not exists データベース名 ; -- データベースを作成
use データベース名 ; -- 使用するデータベースを選択
```
<br>

<b>テーブルを作成</b> `create table テーブル名 ( … );`<br>
テーブル名は複数形で `---s`<br>
```sql
create table テーブル名(
	id int, -- id を 整数型の int で作成
	password varchar(16), -- password を 文字列16文字以下の varchar(16) で作成
	type int DEFAULT 1, -- type の 初期値（指定されない場合のデフォルト値）設定
	update_date datetime -- 更新日用のカラム
);
```
<br>

`id int primary key not null auto_increment` … ID連番のテンプレート<br>

<b>テーブルへデータを挿入</b><br>
`INSERT INTO テーブル名 ( データA, データB ) VALUES(A挿入データ, B挿入データ) ;`<br>
```sql
INSERT INTO blueteam(id, password) VALUES(1, "123");
```