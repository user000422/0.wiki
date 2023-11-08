# 基本情報

| Ver | セキュリティサポート（Extended Support） |
| --- | --- |
| 5.7 | 2023年10月 |
| 8.0 | 2026年4月 |

**設定ファイル** … my.ini（Windows）、my.cnf（Unix）<br>

初期からあるデータベースは文字コードの設定が不適切な場合があるため<br>
作成したデータベースで作業を行うこと（日本語が文字化けするデータベースになっていたりする）<br>
Oracleは文字列を示す場合はシングルクォーテーションで囲む必要がある<br>

**char と varchar の違い**<br>
**char** … 固定長（設定文字数に足りない場合空白を詰める）<br>
**varchar** … 可変長（設定文字数に足りない場合は空白を詰めない）<br>

<br>

# 操作（Unix）
**■設定ファイル（RHEL6）（RHEL8）**… `/etc/my.cnf`<br>
設定ファイル変更手順 : `MySQL停止` > `ファイル編集` > `MySQL起動`<br>

```shell
# ステータス確認（RHEL8）
systemctl status mysqld

# 起動（RHEL8）
systemctl start mysqld

# 接続
# -h : ホスト, -u : ユーザ, -p パスワード, -D データベース名
mysql -hlocalhost  -u sample_user -p -D sample_db

# 再起動（RHEL6 MySQL5）
/etc/init.d/mysqld restart
```

```mysql
# ■接続後

# 文字コード確認
SHOW VARIABLES LIKE 'char%';

# テーブル一覧表示
show tables;
```

```mysql
# ユーザ一覧表示（カラム数が多いため下記のように絞ること）
SELECT user, host FROM mysql.user;

# データベースの作成
CREATE DATABASE sample_db;

# ユーザの作成
CREATE USER 'sample_user'@'localhost' IDENTIFIED BY 'password';

# データベースの操作権限をユーザに付与
GRANT ALL PRIVILEGES ON sample_db.* TO 'sample_user'@'localhost';

# テーブル作成
# オプションはスペース区切り
# サンプルとしてすべてのオプション例
CREATE TABLE m_car_model(
  sample_col varchar(10) COLLATE ujis_japanese_ci NOT NULL PRIMARY KEY DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  sample_num int(5) DEFAULT 0
);

# テーブル定義確認
SHOW FULL COLUMNS FROM sample_table;
```

<br>

**■ダンプ**
```shell
# mysqlコマンドではなく Unixコマンド（mysqlから抜けておく）
mysqldump -u sample_user -p -h localhost sample_db sample_table > /tmp/sample_table_dump.sql
```

<br>

# 旧メモ

**コマンドプロント基本操作**
```sql
mysql -u root -p -- ログイン
mysql -- パスワード入力
show databases; -- データベース一覧を表示
drop database データベース名; -- データベース削除
use データベース名; -- 使用するデータベースを決定

show variables like 'char%'; -- 文字コード確認

[binまでのパス]/mysqld; -- MySQL開始
[binまでのパス]/mysqld stop; -- MySQL停止
```
<br>

**■zip版導入手順**<br>
解凍したファイルを「C直下」に配置<br>
rootユーザーにpasswordを設定する必要がある<br>
```sql
mysql -u root
update mysql use xxxxx -- メモはここまで
flush privxxxxxxxx -- メモはここまで
```
<br>

```sql
desc テーブル名; -- テーブル定義確認

drop table テーブル名; -- テーブル削除

-- テーブル データ登録
INSERT INTO テーブル名(フィールド1, フィールド2)
VALUES(フィールド1のデータ, フィールド2のデータ);
```
<br>
