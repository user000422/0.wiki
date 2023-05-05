# 試験攻略
試験時間 : 120分、出題数 : 72問、合格ライン : 60%（2022/09より 改訂）<br>
出題割合「DBA:55%、SQL:45%」<br>
「すべて選びなさい」は出題されない<br>
「2～3つから選べ」が多い<br>
公式のサンプル問題は20問しかないがかなり有用<br>
https://blogs.oracle.com/oraclemaster/post/oracle-master-studyguide


<br>

# データベース（データベースファイル）
**■制約（整合性制約）**<br>
| 制約 | 表記 | NULL | 説明 |
| --- | --- | --- | --- |
| 主キー | PRIMARY KEY | × | 値の重複禁止 1つの表に1つだけ設定可能 |
| 一意キー | UNIQUE | ○ | 値の重複禁止 |
| NOT NULL | NOT NULL | × | NULL禁止 |
| 外部キー | FOREIGN KEY | ○ | 同じ表または別の表の主キーまたは一意キーを参照する列 参照先の列に登録されていな値は設定不可 |
<br>

## ユーザー
DB作成時に管理者ユーザー（SYS、SYSTEM）が作成される<br>
SYSTEMユーザー … インスタンスの起動、停止は行えない<br>
SYSユーザはデフォルトでSYSDBA権限が付与されている<br>
**SYSDBA権限** … 「インスタンスの起動と停止」と「バックアップとリカバリ」を含む全ての権限<br>
**SYSOPER権限** … SYSDBA権限とほとんど同じだが、データベースの作成権限はない<br>

**■スキーマ**<br>
ユーザーが所持するオブジェクトを格納する箱のようなもの<br>
ユーザー作成時に同名のスキーマが自動作成される<br>
**スキーマオブジェクト** … ユーザが所有するオブジェクト<br>
他ユーザのスキーマオブジェクトにアクセスするには、権限が付与されている必要がある<br>

**■権限**<br>
システム権限 … DBに対しての許可<br>
オブジェクト権限 … 他のユーザーが所有する特定のオブジェクトに対しての許可<br>
| 権限 | 権限種類 | 説明 |
| --- | --- | --- |
| CREATE SESSION | システム | データベースにログイン |
| SELECT | オブジェクト | SELECT |
| CREATE TABLE | システム | 自スキーマに表を作成する権限 |
| SYSDBA★ | システム | 「インスタンスの起動と停止」と「バックアップとリカバリ」を含む全ての権限 |
| SYSOPER★ | システム | SYSDBA権限とほとんど同じだが、データベースの作成権限はない |
| UNLIMITED TABLESPACE | システム | 表領域の使用を無制限とする権限 |
<br>

**■ロール** … 複数の権限をグループ化したもの<br>
PUBLICロール … PUBLICロールに権限を付与するとすべてのユーザーに付与される<br>
事前定義済みロール（データベース作成時に自動作成されるロール）
| 事前定義済みロール | 説明 |
| --- | --- |
| CONNECT | DB接続のためのシステム権限 |
| DBA | ほとんどの管理操作を行えるロール、SYSおよびSYSTEMユーザに付与される |
| SELECT_CATALOG_ROLE | データ・ディクショナリ・ビューへのSELECT権限 |
<br>

**■データディクショナリ** … Oracle内部の管理情報<br>
**■データディクショナリビュー** … データディクショナリを人間が読みやすい形式に変換するSELECT文<br>

## 表領域（TABLESPACE）
表や索引などのデータベースオブジェクトが格納される<br>
表領域を削除すると表領域に格納されているオブジェクトも削除される<br>
表領域はデータファイルをグループ化したものである<br>

表領域の空き容量が不足した場合、データファイルのリサイズもしくはデータファイルの追加をする必要がある<br>

**■特殊な永続表領域**<br>
アプリケーション用のデータを格納してはいけない<br>
**SYSTEM表領域** … データディクショナリなどの管理情報を格納<br>
**SYSAUX表領域** … SYSTEM表領域の補助的役割<br>

データファイルのメンテナンス（削除や再配置）を行う場合はオフラインにする必要がある<br>

関係 … ` セグメント ` > ` エクステント ` > ` データブロック `<br>
**エクステント** … 表領域の最小単位<br>

**■UNDO**<br>
**UNDOデータ** … トランザクションによって変更される前のデータ<br>
UNDOデータは主に「ロールバック」、「フラッシュバック」、「DBリカバリ」、「読取り一貫性」で使われる<br>
UNDOデータはトランザクションのコミット後も一定期間は保存される（UNDO保存期間）<br>
UNDOデータは1つのDBに1つしか使用可能（アクティブ）にできない。<br>
**UNDO保存期間の保証オプション** … UNDO保存期間内にUNDOデータが上書きされるのを防ぐ ※表領域不足に注意<br>

**■ビュー**<br>
ビューは検索高速化の技術ではない<br>
オブジェクト権限などを組み合わせて任意のユーザにビュー権限のみ付与しデータを保護できる<br>

<br>

# インスタンス

| 起動順序 | 状態 | 読み込み |
| --- | --- | --- |
| 0 | SHUTDOWN | |
| 1 | NOMOUNT | 初期化パラメータファイル |
| 2 | MOUNT | 制御ファイル |
| 3 | OPEN | REDOログファイル データファイル |

**■初期化パラメータ** … インスタンスの動作特性を設定するパラメータ<br>
初期化パラメータファイルに設定する<br>
動的パラメータ … インスタンス起動中に変更可能な初期化パラメータ<br>
静的パラメータ … インスタンス起動中に変更不可能な初期化パラメータ<br>
| パラメータ名 | 起動中に変更 | 説明 |
| ---- | ---- | ---- |
| MEMORY_TARGET | ○ | SGAとPGAのメモリを自動管理 上限値を設定 |
| SGA_TARGET | ○ | 自動メモリー管理有効時に、SGAの下限値を設定 |
| PGA_AGGREGATE_TARGET | ○ | 自動メモリー管理有効時に、PGAの下限値を設定 |
<br>

<br>

# ネットワーク
**■リスナー** … クライアントからOracleDBへの接続要求を処理する<br>
DBサーバーで運用を行う<br>
デフォルトでは自動起動しないため起動コマンドで起動させる必要がある<br>
デフォルトリスナー名「LISTENER」<br>

**■listener.ora** … リスナー構成（ファイルはDBサーバ側に配置）<br>
`[ORACLE_HOME]/network/admin/listener.ora`<br>
OUIインストール時にDB作成を行わず、DBCAでDB作成を行った場合はlistener.oraファイルを自分で作成する必要がある<br>
listener.oraファイルを自分で作成する場合は Oracle Net Configuration Assistant を使用する<br>
手順 > リスナー名「LISTENER」> プロトコル「TCP」> ポート「1521」<br>

**■リスナー制御ユーティリティ（lsnrctl）** … コマンドラインベースのリスナー管理ツール<br>
```shell
# コマンド
lsnctl start [リスナー名]    # 起動
lsnctl stop [リスナー名]     # 停止
lsnctl status [リスナー名]   # 状態を確認
lsnctl services [リスナー名] # 詳細情報を確認
```
<br>

tnsnames.ora … DB接続情報（ファイルはクライアント側に配置）<br>
tnsnames.oraファイルを自分で作成する場合は Oracle Net Configuration Assistant を使用する<br>
手順 > ローカル・ネットサービス名構成 > 追加 > プロトコル「TCP」> ポート「1521」<br>

<br>

# ログ
**■ADR（Automatic Diagnostic Repository）** … ログの自動集中管理<br>
ディレクトリパス設定は初期化パラメータ「DIAGNOSTIC_DEST」<br>

**■アラートログ** … 非常に重要なログファイル エラー内容、変更内容、管理情報が出力される<br>
パス : `[ADRホーム]/trace/alert_[SID].log`<br>
1つのインスタンスに1つ存在する<br>
致命的なエラーのみ出力される（SQLの構文エラーや実行エラーは出力されない）<br>

■プロセストレースファイル … サーバープロセス、バックグラウンドプロセスの出力情報が出力されるファイル<br>

■インシデントダンプファイル …インシデント情報が出力されるファイル<br>

<br>

# Oracle Data Pump
データをデータベース外部にエクスポート、外部からデータベースにインポートするツール<br>
`expdp` … エクスポート用コマンドラインツール<br>
`impdp` … インポート用コマンドラインツール<br>
`expdp`はデータベースサーバまたは、データベースサーバ以外のマシンで起動することも可能<br>
コマンドラインツール以外にも「パラメータファイル」や「対話型」などの操作インターフェースがある<br>
ダンプファイルの入出力先のディレクトリを事前に決めておく必要がある（「CREATE DIRECTORY」）<br>
動作モードを指定しなかった場合は接続したユーザのすべてのオブジェクトを対象とする<br>
```shell
# expdp エクスポート スキーマモード（接続したユーザのすべてのオブジェクトをエクスポート）
expdp sample_user/pass SCHEMAS=sample_user DUMPFILE=dmp_dir:expdat.dmp

# expdp エクスポート 表モード（指定テーブルのみエクスポート）
expdp sample_user/pass DUMPFILE=dmp_dir:expdat.dmp TABLES=emp, dept

# impdp インポート スキーマモード
impdp sample_user/pass SCHEMAS=sample_user DUMPFILE=dmp_dir:expdat.dmp

# impdp インポート 表モード
impdp sample_user/pass DUMPFILE=dmp_dir:expdat.dmp TABLES=emp, dept
```

<br>

# SQL*Loader
OSファイルシステム上データをOracleデータベースの表にロードするツール<br>
SQL*Loader制御ファイルにロードする表や形式などを記述する<br>
コマンド`sqlldr`でSQL*Loaderを起動する<br>
```shell
# control 制御ファイルの名称
sqlldr sample_user/sample_pass control=sample.ctl
```

**■SQL*Loader エクスプレスモード**<br>
Oracle12cから導入されたモード<br>
SQL*Loader制御ファイルの用意が不要に<br>
ロードするデータファイルは必要（[対象テーブル名].dat）<br>
```shell
# エクスプレスモード
# TABLE 対象テーブル ※必須
sqlldr sample_user/sample_pass TABLE=sample_table
```

<br>

