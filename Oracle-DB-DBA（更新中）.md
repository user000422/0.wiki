## 基本
**RDBMS（リレーショナルデータベース管理システム）**… 行、列、表でデータを管理するシステム<br>

**データベースファイル**<br>
**データファイル** … <br>
**REDOログファイル** … <br>
**制御ファイル** … DBに関する様々な管理情報が格納されている<br>

DB作成時には、初期管理者として ` SYS ` ユーザが登録される<br>
` SYS ` ユーザはデフォルトで ` SYSDBA ` 権限が付与されている<br>

**ユーザー属性** … ユーザアカウントに設定<br>
ユーザー名、パスワード<br>
アカウントステータス（ロック） … ロックされているとDBにログインできない<br>
デフォルト表領域、一時表領域、表領域の割当て制限<br>
<br>

## 表（TABLE）
**データ型**<br>
| データ型 | 長 | 説明 |
| ---- | ---- | ---- |
| CHAR | 固定長文字型 | 固定長の文字データ 最大2000バイト |
| VARCHAR2 | 可変長文字型 | 可変長の文字データ 最大長サイズの指定が必須 最大4000バイト |
| DATE | 固定長日付型 | 日付と時刻のデータ型 |
| NUMBER | 可変長数値型 | 数値データ 第一引数に精度、第二引数に小数点以下桁数 |
<br>

**整合性制約**<br>
| 制約 | 表記 | 説明 |
| ---- | ---- | ---- |
| NOT NULL | NOT NULL | NULL禁止 |
| 一意キー | UNIQUE | 値の重複禁止（NULL許容） |
| 主キー | PRIMARY KEY | 値の重複禁止（NULL禁止）1つの表に1つだけ設定可能 |
| 外部キー | FOREIGN KEY | 同じ表または別の表の主キーまたは一意キーを参照する列 参照先の列に登録されていな値は設定不可 |

**インデックス** … 表データの検索を高速にするためのオブジェクト<br>
表に関連付けされる<br>
列の値の種類が多い場合は効果が大きい（値が0、1のみは効果が小さい）<br>
WHERE句の条件によく指定される列は効果が大きい<br>

<br>

## 表領域（TABLESPACE）
表や索引などのデータベースオブジェクトが格納される<br>
表領域を削除すると表領域に格納されているオブジェクトも削除される<br>
```sql
-- TABLESPACE 作成
CREATE TABLESPACE sample_tablespace
DATEFILE 'sample_path/sample_tablespace.dbf' SIZE 50M;

-- 表領域の拡張 サイズ変更（既存のデータファイルを手動で拡張）
ALTER DATABASE DATAFILE 'sample_path/sample_tablespace.dbf' RESIZE 1G;

-- 表領域の拡張 既存のデータファイルに自動拡張設定
ALTER DATABASE DATAFILE 'sample_path/sample_tablespace.dbf'
AUTOEXTEND ON
NEXT 512k MAXSIZE 500M;

-- TABLESPACE 削除
ALTER TABLESPACE sample_tablespace OFLINE; -- 表領域がアクティブの場合、オフラインに
DROP TABLESPACE sample_tablespace INCLUDING CONTENTS;
```
<br>

## UNDO
**UNDOデータ** … トランザクションによって変更される前のデータ<br>
UNDOデータは主に「ロールバック」、「フラッシュバック」、「DBリカバリ」、「読取り一貫性」で使われる<br>
UNDOデータはトランザクションのコミット後も一定期間は保存される（UNDO保存期間）<br>
**UNDO保存期間の保証オプション** … UNDO保存期間内にUNDOデータが上書きされるのを防ぐ ※表領域不足に注意<br>
<br>

## SQL*Plus
CUI DB管理ツール SQL操作<br>

**SQL*Plus 起動と接続**
```bat
rem ユーザ名とパスワード（ローカル接続の場合は、接続識別子は不要）
sqlplus sample/1234

rem ユーザ名とパスワードと接続識別子（リモート接続の場合は、接続識別子が必要）
sqlplus sample/1234@orcl

rem ユーザ名とパスワード（管理者で接続）
sqlplus sys/1234 as sysdba
```

**SQL*Plus 起動と接続（/nolog DB接続せずに起動）**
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

## SQL Developer
GUI DB管理ツール<br>
<br>

## SQL*Loader
外部ファイルに保存されている大量のデータをバッチ処理で読み込む<br>
データファイル … ロードするデータが記述されているファイル（.csv）<br>
制御ファイル … ロード方法や場所などが記述されているファイル（.ctl）<br>
<br>

## EM Express（11gではEMDC）
Webブラウザ DB管理、監視ツール<br>
起動、停止、バックアップ、リカバリは行えない<br>
Webブラウザでアクセス ` https://DBホスト名:5500/em ` ※5500はデフォルトポート番号<br>
OUIインストール時に自動でインストールされる<br>

ポートを調べる
```sql
SELECT DBMS_XDB_CONFIG.GETHTTPSPORT FROM DUAL;
```
<br>

**ユーザアカウント作成方法**<br>
`セキュリティ` > `ユーザー` > `ユーザーの作成`<br>
権限では「CREATE SESSION」を付与すること（DB接続許可権限）<br>

**ユーザ属性変更**<br>
`セキュリティ` > `ユーザー` > ユーザを選択 > `アクション`<br>
アクションメニューで変更したい項目を選択<br>
<br>

## SQL
**DML（データ操作言語）**… INSERT UPDATE DELETE<br>
**DDL（データ定義言語）**… CREATE DROP ALTER TRUNCATE<br>
**DCL（データ制御言語）**… GRANT REVOKE<br>
**トランザクション制御** … COMMIT ROLLBACK<br>

```sql
SELECT dbms_xdb_config.gethttpsport FROM DUAL; -- EM Express ポート番号取得

-- インデックス 作成
CREATE INDEX sample_index -- インデックス名
ON sample_table( -- テーブル名
  user_id -- インデックス対象カラム
);

-- インデックス削除（インデックス名を指定）
DROP INDEX sample_index;

-- 制御ファイルのフルパス取得
SELECT name FROM V$CONTROLFILE;
```
<br>

## PL/SQL（拡張SQL）
**DECLARE** … 宣言部 変数などを定義<br>
**BEGIN～END** … 処理部<br>

**SELECT INTO** … SELECT結果を変数に代入（主にMAXやCOUNTで使う）<br>
結果が0件、複数件の場合はエラー<br>
```sql
-- SELECT INTO 基本型
DECLARE
 c_userId sample_table.userId%TYPE; -- 変数宣言（SELECT結果を代入）
BEGIN
  SELECT userId
  INTO c_userId -- 
  FROM sample_table;
END
```
<br>

**CASE** … 分岐<br>
WHEN … 条件式、THEN … 結果<br>
単純CASE式では複雑な条件が指定できない<br>
IFより簡潔に記述できる<br>
ORDER BYに対しても使える<br>
```sql
-- 単純CASE式 基本型
SELECT
  userId,
  CASE color -- 対象カラム
    WHEN 'red' THEN 'apple' -- 条件
    ELSE 'no fruits' -- 条件に一致しなかった場合
  END AS result -- 出力カラム（自身で定義）
FROM sample_table;

-- 検索CASE式 基本型
SELECT
  userId,
  CASE
    WHEN age < 19 THEN 'young' -- 条件
    ELSE 'old' -- 条件に一致しなかった場合
  END
FROM sample_table;
```
<br>

## ネットワーク
**Oracle Net** … クライアントがDB（DBサーバ）へアクセスするためのツール<br>
クライアント/サーバ接続では、DBサーバとクライアントにOracle Netのインストールが必要<br>
Webクライアント接続では、DBサーバとWebサーバにOracle Netのインストールが必要<br>

サービス … クライアントがDBを判別する際に利用する<br>

**リスナー** … クライアントからOracleDBへの接続要求を処理する<br>
DBサーバーで運用を行う<br>
デフォルトでは自動起動しないため、起動コマンドで起動させる必要がある<br>
```bat
rem リスナー起動（リスナー名が「LISTENER」以外の場合はリスナー名も記述）
lsnrctl start

rem リスナー停止（リスナー名が「LISTENER」以外の場合はリスナー名も記述）
lsnrctl stop

rem リスナー稼働確認（リスナー名が「LISTENER」の場合）
lsnrctl status listener
```

**listener.ora** … リスナー構成（ファイルはDBサーバ側に配置）<br>
OUIインストール時にDB作成を行わず、DBCAでDB作成を行った場合はlistener.oraファイルを自分で作成する必要がある<br>
listener.oraファイルを自分で作成する場合は ` Oracle Net Configuration Assistant ` を使用する<br>
手順 > リスナー名「LISTENER」> プロトコル「TCP」> ポート「1521」<br>

**tnsnames.ora** … DB接続情報（ファイルはクライアント側に配置）<br>
**ローカルネーミング** … 「tnsnames.ora」を利用し、ネットサービス名と接続記述子をマッピング<br>
tnsnames.oraファイルを自分で作成する場合は ` Oracle Net Configuration Assistant ` を使用する<br>
手順 > ローカル・ネットサービス名構成 > 追加 > プロトコル「TCP」> ポート「1521」<br>

**接続記述子** … DBへの接続情報 listener.oraに記述されている情報など<br>
**ネットサービス名** … 接続記述子に付けた名前<br>
接続記述子例
```
ネットサービス名 =
  (DESCRIPTION =
    (ADDRESS=LIST =
      (ADRESS = (PROTOCOL = TCP)(HOST = ホスト名)(port = 1521)
    )
    (CONNECT_DATA =
      (SERVICE_NAME = サービス名)
    )
```

**接続文字列** … 「ユーザ名」、「パスワード」、「@」、「接続識別子」 で構成<br>
接続識別子は「接続記述子」か「ネットサービス名」で指定<br>

**Oracle Net Manager** … 「listener.ora」、「tnsnames.ora」を編集するツール<br>

## インスタンス（Oracle インスタンス）
OracleDBは、OracleインスタンスとOracleDBで構成<br>
システム識別子（SID） … インスタンスを区別 環境変数` ORACLE_SID `<br>
ユーザがDBにアクセスするにはインスタンスが起動してなければならない<br>

SQL*Plusを利用したインスタンスの起動 ※SYSDBA権限が必要<br>
```sql
startup -- インスタンス起動
shutdown immediate -- インスタンス停止 オプションimmediate（即時終了）
```
<br>

**SGA（システムグローバル領域）** … OSの共有メモリ内に確保される領域<br>
よく使用されるデータをSGA上にキャッシュすることでパフォーマンス悪化を防ぐ<br>

**PGA（プログラムグローバル領域）** … プロセスが個々に保持する非共有メモリ領域<br>

**Oracleバックグラウンドプロセス** … プロセス郡（インスタンス起動時に自動起動）<br>
Oracleがスムーズに動作するために管理<br>

**インスタンスの起動からデータベースオープン**<br>
1.SHUTDOWN … インスタンス停止、データベースクローズ<br>
2.NOMOUNT  … インスタンス起動、SGA割り当て<br>
3.MOUNT    … 制御ファイルをオープン<br>
4.OPEN     … データベースオープン、REDOログファイル読書可能、データファイル読書可能<br>

**初期化パラメータ** … インスタンスの動作特性を設定<br>
初期化パラメータは、初期化パラメータファイルに記載<br>
動的初期化パラメータ … インスタンス起動中に変更可能な初期化パラメータ<br>
静的初期化パラメータ … インスタンス起動中に変更不可能な初期化パラメータ<br>

## バックアップ
**SQL Developerでバックアップ**<br>
テーブルを選択 > 右クリック > エクスポート<br>

**コマンド**<br>
```sql
-- TABLE EXPORT（テーブル指定でエクスポート）
-- EXPDP ユーザ/パスワード@接続文字列
EXPDP user/pass@orcl TABLES=sample_tableA, sample_tableB
DIRECTORY=sample_dir DUMPFILE=sample_dmp.dmp LOGFILE=exp.log

-- TABLE IMPDP（テーブル指定でインポート）
-- IMPDP ユーザ/パスワード@接続文字列
IMPDP user/pass@orcl TABLES=sample_tableA, sample_tableB
DIRECTORY=sample_dir DUMPFILE=sample_dmp.dmp LOGFILE=imp.log
```
<br>

## 環境構築
**OUI（Oracle Universal Installer）**… GUIでOracleをインストールできるソフトウェア<br>
インストール要件を満たしているか確認できる<br>

**DBCA（Oracle Database Configuration Assistant）**… データベースを作成できるソフトウェア<br>

## その他

**COALESCE** … カラムnullの場合、第二引数の値を設定<br>
```sql
-- 第一引数:カラム、第二引数:nullだった場合の値
SELECT COALESCS (userId, 1) FROM sampleTable;
```
<br>

## その他
sqlnet.ora … プロファイル構成（ファイルはどこに配置しても問題なし）<br>

**間違えてテーブルのデータをすべて削除してしまった場合の対応**
```sql
SELECT * FROM sampleTable
AS OF TIMESTAMP TO_TIMESTAMP('2021-01-01 10:00:00'), ('YYYY-MM-DD HH24:MI:SS');
```
<br>

