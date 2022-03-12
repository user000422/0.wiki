## 基本
**RDBMS（リレーショナルデータベース管理システム）**… 行、列、表でデータを管理するシステム<br>

**DML（データ操作言語）**… INSERT UPDATE DELETE<br>
**DDL（データ定義言語）**… CREATE DROP ALTER TRUNCATE<br>
**DCL（データ制御言語）**… GRANT REVOKE<br>
**トランザクション制御** … COMMIT ROLLBACK<br>

**データベースファイル**<br>
**データファイル** … 表や索引を格納<br>
**REDOログファイル** … DBの更新履歴を記録 障害復旧に使用される<br>
**制御ファイル** … DBに関する様々な構成情報および管理情報を記録 多重化推奨<br>

<br>

## ユーザー
OracleDBには管理者ユーザー（SYS、SYSTEM）があらかじめ作成される<br>

**ユーザー属性** … ユーザアカウントに設定<br>
ユーザー名、パスワード<br>
アカウントステータス（ロック） … ロックされているとDBにログインできない<br>
デフォルト表領域、一時表領域、表領域の割当て制限<br>
QUOTA … ユーザーが表領域内で使用できる割当て制限<br>

**■権限**<br>
SYSユーザはデフォルトでSYSDBA権限が付与されている<br>
**システム権限** … DB操作（CREATE）<br>
**オブジェクト権限** … オブジェクト操作（SELECT、UPDATE）<br>
**SYSDBA権限** … 「インスタンスの起動と停止」と「バックアップとリカバリ」を含む全ての権限<br>
**SYSOPER権限** … SYSDBA権限とほとんど同じだが、データベースの作成権限はない<br>

**プロファイル** … パスワードポリシーを定義<br>

**ロール** … 複数の権限をグループ化したもの<br>
**DBAロール（事前定義済みロール）**… ほとんどの管理操作を行えるロール、SYSおよびSYSTEMユーザに付与される<br>

<br>

## スキーマ
ユーザーが所持するオブジェクトを格納する箱のようなもの<br>
ユーザー作成時に同名のスキーマが自動作成される<br>

**スキーマオブジェクト** … ユーザが所有するオブジェクト<br>
他ユーザのスキーマオブジェクトにアクセスするには、権限が付与されている必要がある<br>

<br>

## 表（TABLE）
**データ型**<br>
| データ型 | 長 | 説明 |
| ---- | ---- | ---- |
| CHAR | 固定長文字型 | 固定長の文字データ 最大2000バイト ※指定文字数に満たない場合空白埋めされる |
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

表領域の空き容量が不足した場合、<br>
データファイルのりサイズもしくは、データファイルの追加をする必要がある<br>

**SYSTEM表領域** … データディクショナリを格納<br>
**SYSAUX表領域** … SYSTEM表領域の補助的役割<br>

データファイルのメンテナンス（削除や再配置）を行う場合はオフラインにする必要がある<br>

<br>

## UNDO
**UNDOデータ** … トランザクションによって変更される前のデータ<br>
UNDOデータは主に「ロールバック」、「フラッシュバック」、「DBリカバリ」、「読取り一貫性」で使われる<br>
UNDOデータはトランザクションのコミット後も一定期間は保存される（UNDO保存期間）<br>
UNDOデータは1つのDBに1つしか使用可能（アクティブ）にできない。
**UNDO保存期間の保証オプション** … UNDO保存期間内にUNDOデータが上書きされるのを防ぐ ※表領域不足に注意<br>
<br>

## ツール
**■SQL*Loader** … 外部ファイルをデータベースにロードする<br>
外部ファイルに保存されている大量のデータをバッチ処理で読み込む<br>
データファイル … ロードするデータが記述されているファイル（.csv）<br>
制御ファイル … ロード方法や場所などが記述されているファイル（.ctl）<br>

**ダイレクト・パス** … データベース・バッファ・キャッシュを経由せずに直接データファイルに書き込むロード方法<br>

**■SQL Developer** … GUI DB管理ツール<br>

**■Recovery Manager** … バックアップ取得ツール<br>

**■Data Pump** … あらゆる単位でデータをインポート、エクスポートするツール<br>

**■OUI（Oracle Universal Installer）**… GUIでOracleをインストールできるソフトウェア<br>
インストール要件を満たしているか確認できる<br>
インストールされている製品の一覧を確認できる<br>
製品をアンインストールできる<br>

**■DBCA（Oracle Database Configuration Assistant）**… データベースの作成・削除を行える<br>
既存データベースからテンプレートを作成できる<br>
高速リカバリ領域の指定ができる<br>
サンプルスキーマの作成ができる<br>
SQL `CREATE DATABASE`で作成したデータベースは削除できない<br>

**■Cloud Control** … Webブラウザ上で複数のデータベースを管理する<br>

<br>

## SQL*Plus
CUI DB管理ツール SQL操作<br>

**SQL*Plus 起動と接続**
```bat
rem ユーザ名とパスワード（ローカル接続の場合は、接続識別子は不要）
sqlplus sample/1234

rem ユーザ名とパスワードと接続識別子（リモート接続の場合は、接続識別子が必要）
sqlplus sample/1234@orcl

rem SYSユーザーで接続（SYSDBA権限）
sqlplus / as sysdba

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

## ネットワーク
**Oracle Net** … クライアントがDB（DBサーバ）へアクセスするためのツール<br>
クライアント/サーバ接続では、DBサーバとクライアントにOracle Netのインストールが必要<br>
Webクライアント接続では、DBサーバとWebサーバにOracle Netのインストールが必要<br>

サービス … クライアントがDBを判別する際に利用する<br>

**リスナー** … クライアントからOracleDBへの接続要求を処理する<br>
DBサーバーで運用を行う<br>
デフォルトでは自動起動しないため、起動コマンドで起動させる必要がある<br>

**リスナー制御ユーティリティ（lsnrctl）** … コマンドでリスナーを管理<br>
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

<br>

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

**AMM（自動メモリー管理）** … SGAとPGAのメモリを自動管理<br>
**ASMM（自動共有メモリー管理）** … SGAのメモリを自動管理<br>

**バックグラウンドプロセス**
| プロセス名 | タイミング | 役割 |
| --- | --- | --- |
| データベースライター（DBWn） | チェックポイント発生 | データファイルへ書き込み |
| ログライター（LGWR） | コミット | REDOログファイルへ書き込み |
| チェックポイント（CKPT） | チェックポイント発生 | DBWnへ書き込み指示 |
| プロセスモニター（PMON） | プロセス異常終了 | リソースの後処理 |
<br>

**サーバープロセス** … ユーザープロセスから送信されたSQLを実行するプロセス<br>
REDOログバッファへ変更履歴を書き込む<br>

**データベースバッファキャッシュ** … ブロックの読み出しと書き込みを向上させるメモリー領域<br>

**Oracleバックグラウンドプロセス** … プロセス郡（インスタンス起動時に自動起動）<br>
Oracleがスムーズに動作するために管理<br>

**共有プール** … 解析済みSQLをキャッシュし、再実行時の負荷を減らす<br>

**インスタンスの起動からデータベースオープン**<br>
1.SHUTDOWN … インスタンス停止、データベースクローズ<br>
2.NOMOUNT  … インスタンス起動、SGA割り当て、初期化パラメータファイル読み込み<br>
3.MOUNT    … 制御ファイルをオープン<br>
4.OPEN     … データベースオープン、REDOログファイル読書可能、データファイル読書可能<br>

**初期化パラメータ** … インスタンスの動作特性を設定<br>
初期化パラメータは、初期化パラメータファイルに記載<br>
動的初期化パラメータ … インスタンス起動中に変更可能な初期化パラメータ<br>
静的初期化パラメータ … インスタンス起動中に変更不可能な初期化パラメータ<br>
| パラメータ名 | 起動中に変更 | 説明 |
| ---- | ---- | ---- |
| MEMORY_TARGET | ○ | SGAとPGAのメモリを自動管理 上限値を設定 |
| SGA_TARGET | ○ | 自動メモリー管理有効時に、SGAの下限値を設定 |
| PGA_AGGREGATE_TARGET | ○ | 自動メモリー管理有効時に、PGAの下限値を設定 |

<br>

## バックアップ
**SQL Developerでバックアップ**<br>
テーブルを選択 > 右クリック > エクスポート<br>

**ARCHIVELOGモード** … 変更履歴を保管<br>
メディアリカバリを行うにはARCHIVELOGモードでなければならない<br>
オンラインバックアップが可能<br>
トランザクションの完全なリカバリが可能<br>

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

## その他
sqlnet.ora … プロファイル構成（ファイルはどこに配置しても問題なし）<br>

**間違えてテーブルのデータをすべて削除してしまった場合の対応**
```sql
SELECT * FROM sampleTable
AS OF TIMESTAMP TO_TIMESTAMP('2021-01-01 10:00:00'), ('YYYY-MM-DD HH24:MI:SS');
```
<br>

