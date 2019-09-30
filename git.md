**コミット** … 履歴

ユーザーネーム設定 `git config --global user.name "○○○○"` <br>
メールアドレス設定 `git config --global user.email "○○○○@○○○○"`

**設定確認** <br>
リスト表示 `git config --global --list` <br>
ユーザーネーム表示 `git config user.name`

**GUI を使う** <br>
起動 `git gui`

**ディレクトリ操作** <br>
ディレクトリ移動 `cd ディレクトリ名` <br>
ディレクトリ作成 `mkdir プロジェクト名`

リポジトリにファイルを追加 `git add ファイル名` <br>

コミット `git commit -m "コメント"` <br>

ログ確認 `git log` <br>

**リポジトリの作成**
```sql
cd ディレクトリ名 --作成場所のディレクトリ名
mkdir ディレクトリ名 --作成するディレクトリ名
cd ディレクトリ名 --今作成したディレクトリ名
git init -- .git サブディレクトリ作成
```