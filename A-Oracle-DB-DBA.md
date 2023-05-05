## 基本
**RDBMS（リレーショナルデータベース管理システム）**… 行、列、表でデータを管理するシステム<br>

**DML（データ操作言語）**… SELECT INSERT UPDATE DELETE<br>
**DDL（データ定義言語）**… CREATE DROP ALTER TRUNCATE<br>
**DCL（データ制御言語）**… GRANT REVOKE<br>
**トランザクション制御** … COMMIT ROLLBACK<br>

**■環境変数**<br>
ORACLE_BASE … xxxxx<br>
ORACLE_HOME … Oracleソフトをインストールするディレクトリ<br>
ORACLE_SID  … Oracleインスタンス名<br>

**■データベースファイル**<br>
データファイル … 表や索引を格納<br>
REDOログファイル … DBの更新履歴を記録 障害復旧に使用される<br>
制御ファイル … DBに関する様々な構成情報および管理情報を記録 多重化推奨<br>

<br>

# データベース（データベースファイル）
## 表（TABLE）
**■表命規則**<br>
数字、記号以外の文字で始まること<br>
30バイト以下であること<br>


**■データ型**<br>
| データ型 | 長 | 説明 |
| ---- | ---- | ---- |
| CHAR | 固定長文字型 | 固定長の文字データ 最大2000バイト ※指定文字数に満たない場合空白埋めされる |
| VARCHAR2 | 可変長文字型 | 可変長の文字データ 最大長サイズの指定が必須 最大4000バイト |
| DATE | 固定長日付型 | 日付と時刻のデータ型 |
| NUMBER | 可変長数値型 | 数値データ 第一引数に精度、第二引数に小数点以下桁数 |
<br>

**■索引（インデックス）** … 表データの検索を高速にするためのオブジェクト<br>
表が削除されると索引も削除される<br>
列の値の種類が多い場合は効果が大きい（値が0、1のみは効果が小さい）<br>
WHERE句の条件によく指定される列は効果が大きい<br>
主キー、一意キーに暗黙的に索引が作成される<br>

<br>

## ツール
**■SQL*Loader** … 外部ファイルをデータベースにロードする<br>
外部ファイルに保存されている大量のデータをバッチ処理で読み込む<br>
データファイル … ロードするデータが記述されているファイル（.csv）<br>
制御ファイル … ロード方法や場所などが記述されているファイル（.ctl）<br>

**ダイレクト・パス** … データベース・バッファ・キャッシュを経由せずに直接データファイルに書き込むロード方法<br>

**■SQL Developer** … GUI DB管理ツール<br>
オブジェクトの管理、データの管理、PL/SQL開発、SQLワークシート、データベース管理タスク<br>

**■Oracle Net Manager**<br>
` listener.ora ` 、` tnsnames.ora ` の編集<br>

**■Recovery Manager** … バックアップ取得ツール<br>

**■Data Pump** … あらゆる単位でデータをインポート、エクスポートするツール<br>

**■OUI（Oracle Universal Installer）**… GUIでOracleをインストールできるソフトウェア<br>
インストール要件を満たしているか確認できる<br>
インストールされている製品の一覧を確認できる<br>
製品をアンインストールできる<br>

**■Cloud Control** … Webブラウザ上で複数のデータベースを管理する<br>

<br>

## ツール DBCA（Oracle Database Configuration Assistant）
データベースの作成・削除を行える<br>
高速リカバリ領域の指定ができる<br>
サンプルスキーマの作成ができる<br>
SQL `CREATE DATABASE`で作成したデータベースは削除できない<br>

**■テンプレート**<br>
既存データベースからテンプレートを作成できる<br>
**シード・テンプレート** … データベースの構造と物理データファイルの構造が含まれる<br>
**非シード・テンプレート** … データベースの構造が含まれる<br>

<br>

## ツール EM Express（11gではEMDC）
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

**tnsnames.ora** … DB接続情報（ファイルはクライアント側に配置）<br>
tnsnames.oraファイルを自分で作成する場合は ` Oracle Net Configuration Assistant ` を使用する<br>
手順 > ローカル・ネットサービス名構成 > 追加 > プロトコル「TCP」> ポート「1521」<br>

**■ネーミングメソッド**<br>
**ローカルネーミング** … 「tnsnames.ora」を利用し、ネットサービス名と接続記述子をマッピング<br>
**xxxxxネーミング** … xxxxx<br>

**接続記述子** … DBへの接続情報 listener.oraに記述されている情報など<br>
**接続識別子（ネットサービス名）** … 接続記述子に付けた名前<br>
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
インスタンスの起動ステップ 「SHUTDOWN」>「NOMOUNT」>「MOUNT」>「OPEN」<br>
OracleDBは、OracleインスタンスとOracleDBで構成<br>
システム識別子（SID） … インスタンスを区別 環境変数` ORACLE_SID `<br>
ユーザがDBにアクセスするにはインスタンスが起動してなければならない<br>

**■SGA（システムグローバル領域）** … OSの共有メモリ内に確保される領域<br>
よく使用されるデータをSGA上にキャッシュすることでパフォーマンス悪化を防ぐ<br>
**データベースバッファキャッシュ** … ブロックの読み出しと書き込みを向上させるメモリー領域<br>
**REDOログバッファ** … REDOログファイルに書き込む前のデータを一時的に保管<br>
**共有プール** … 解析済みのSQLやデータディクショナリをキャッシュ、再実行時の負荷を減らす<br>
**Javaプール** … Java用<br>
**ラージプール** … バックアップや並行処理の作業領域<br>

**■PGA（プログラムグローバル領域）** … プロセスが個々に保持する非共有メモリ領域<br>

**AMM（自動メモリー管理）** … SGAとPGAのメモリを自動管理<br>
**ASMM（自動共有メモリー管理）** … SGAのメモリを自動管理<br>

**サーバープロセス** … ユーザープロセスから送信されたSQLを実行するプロセス<br>
REDOログバッファへ変更履歴を書き込む<br>
専用サーバープロセスと、共有サーバープロセスがある<bR>

**インスタンスの起動からデータベースオープン**<br>
1.SHUTDOWN … インスタンス停止、データベースクローズ<br>
2.NOMOUNT  … インスタンス起動、SGA割り当て、初期化パラメータファイル読み込み<br>
3.MOUNT    … 制御ファイルをオープン<br>
4.OPEN     … データベースオープン、REDOログファイル読書可能、データファイル読書可能<br>

**■インスタンス停止モード**<br>
| 停止モード | 説明 |
| ---- | ---- |
| NORMAL | 切断を待機 |
| TRANSACTIONAL | トランザクションを待機 |
| IMMEDIATE | 即時停止 インスタンリカバリなし |
| ABORT | 即時停止 インスタンリカバリあり |

<br>

## 管理

<br>

## アドバイザ
**■セグメントアドバイザ** … 断片化された未使用領域を検出<br>
自動実行<br>

**■SQLチューニングアドバイザ** … 単一のSQLを分析しパフォーマンス向上をアドバイス<br>
自動実行<br>
新しい索引の推奨を行う<br>
履歴SQL … 過去の任意のSQL文を24時間単位で分析する<br>
対象となるSQLはSELECTのみ<br>
トップ・アクティビティ … 過去1時間に実行された、最もリソースが集中したSQL文を分析する<br>

**■SQLアクセスアドバイザ** … ワークロード全体のSQLを分析しパフォーマンス向上をアドバイス<br>
マテリアライズドビューの作成の推奨を行う<br>
パーティション表の作成の推奨を行う<br>

**■UNDOアドバイザ** … UNDO表領域の最小サイズをアドバイス<br>

**■MTTRアドバイザ** … インスタンス・リカバリにかかる平均時間をチューニング<br>

<br>

## バックアップ
**SQL Developerでバックアップ**<br>
テーブルを選択 > 右クリック > エクスポート<br>

**■稼働モード**
|  | NOARCHIVELOGモード | ARCHIVELOGモード |
| --- | --- | --- |
| インスタンスリカバリ | ○ | ○ |
| メディアリカバリ | - | ○ |
| バックアップ | 一貫性 | 一貫性、非一貫性 |
| トランザクションの完全リカバリ | - | ○ |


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

**■Real Application Clusters** … <br>
**■Automatic Storage Management** … <br>
**■Data Guard** … <br>
**■Clusterware** … <br>

**間違えてテーブルのデータをすべて削除してしまった場合の対応**
```sql
SELECT * FROM sampleTable
AS OF TIMESTAMP TO_TIMESTAMP('2021-01-01 10:00:00'), ('YYYY-MM-DD HH24:MI:SS');
```
<br>

