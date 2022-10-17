## 基本
**■実行可能なコマンド**<br>
SQL、SQL*Plusコマンド、PL/SQL<br>

<br>

## 起動と接続
**ローカル接続 ※環境変数ORACLE_SIDにインスタンスSIDの設定が必須**<br>
ユーザ名とパスワードを指定
```bat
sqlplus sample/1234
```
<br>

**xxx**
```bat
rem ユーザ名とパスワードと接続識別子（リモート接続の場合は、接続識別子が必要）
sqlplus sample/1234@orcl
```
<br>

**SYSユーザで接続**<br>
オプション「as sysdba」が必須<br>
```bat
rem ユーザ名とパスワード
sqlplus sys/1234 as sysdba

rem OS認証で接続（ユーザ名とパスワード省略）
sqlplus / as sysdba
```
<br>

```bat
rem 起動コマンド（DB接続せずに起動）
sqlplus /nolog

rem DB接続（管理者権限 : OS認証）
connect / as sysdba

rem DB接続（管理者権限 : パスワード認証）
connect ユーザー名/パスワード as sysdba

rem DB接続（サービス指定）
connect ユーザー名/パスワード@ネットサービス名

rem DB接続（簡易接続ネーミング）
connect ユーザー名/パスワード@サーバ名:1521/サービス名
```
<br>

## SQL*Plusコマンド
セミコロンで終了する必要はない<br>

**■SET** … SQL*Plusシステム変数を設定
```bat
SET PAGESIZE 100 -- 1ページの行数 ※初期値 14
SET LINESIZE 100 -- 1行に表示する文字（バイト数） ※初期値 80 ※spool出力にも影響

SET HEADING OFF -- SELECT結果などのヘッダ表示（カラム名など） ※初期値 ON
SET NULL @ -- nullデータを別の文字に置換して表示
```
<br>

**■COLUMN** … 列の表示形式を設定、確認
```bat
rem name列の表示設定（例:半角12）
COLUMN name format a12
```
<br>

**■SHOW** … xxxの確認<br>
```bat
rem 初期化パラメータの設定値を確認
SHOW PARAMETERS
```
<br>

**■STARTUP** … インスタンスの起動<br>
SYSDBA権限が必須
```bat
rem インスタンスを起動（OPEN状態まで）
STARTUP

rem インスタンスを起動（NOMOUNT状態まで）
STARTUP NOMOUNT
```
<br>

**■DESCRIBE** … テーブルの列定義を確認<br>
```bat
DESCRIBE sample_table
```
<br>

<br>

## その他
**PROMPT** … メッセージ出力
```sql
PROMPT Hello
```
<br>

**SPOOL** … ログ出力
```sql
SPOOL c:\log.txt --　パスとファイル名
SELECT * FROM sample;
SPOOL OFF

SPOOL C:\log.txt APPEND -- 上書きせず追記
```
<br>

**環境変数** … SQLPLUS起動に使われる変数 ※シェルスクリプト側で記述<br>
```sh
export ORACLE_SID=xxx #接続識別子 DB名 ※必須
export ORACLE_BASE=xxx #Oracleパス パスを使い回すための補助用
export ORACLE_HOME=xxx #Oracleインストールディレクトリ ※必須
export PATH=${ORACLE_HOME}/bin:${PATH} #Oracleインストールディレクトリのbin
export NLS_LANG=Japanese_Japan.AL32UTF8 #クライアント表示用文字コード ※LANGと一致させないと文字化けを起こす
```
<br>

**OracleDB 表領域作成**
```sql
--前提sqlplusログイン
CREATE TABLESPACE SAMPLESPACE
DATAFILE 'C:/path/sample.dbf' --パス
SIZE 100M --サイズ
AUTOEXTEND ON --自動拡張 ON OFF
NEXT 1024k MAXSIZE UNLIMITED
EXTENT MANAGEMENT LOCAL AUTOALLOCATE
SEGMENT SPACE MANAGEMENT AUTO;
ONLINE --表領域を使用可にする 否OFFLINE

COMMIT
```
<br>

## DBAwikiから移行

**SQL*Plus（バッチモード）** … バッチファイル（拡張子 : sql）で操作<br>
```bat
rem コマンドプロンプトからファイル名を指定してバッチを実行
@c:\sample_file.sql

rem SQL*Plus起動とバッチ実行
sqlplus sampleuser/samplepassword @c:\sample_file.sql

rem 引数を指定して実行
@c:\sample_file.sql 100
```
<br>

**Oracle Client導入手順（linux）**<br>
zip配置<br>
展開<br>
パス設定<br>
tnsnames.ora設定<br>
のみ<br>
