# データベース（データベースファイル）

**■データディクショナリ** … Oracle内部の管理情報<br>
**■データディクショナリビュー** … データディクショナリを人間が読みやすい形式に変換するSELECT文<br>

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
