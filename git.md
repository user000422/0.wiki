**■ブランチ種類（応用情報より）**<br>

| ブランチ名 | 説明 |
| --- | --- |
| main | 永続管理 マージのみ許可 |
| develop | 開発の軸 マージのみ許可 |
| feature | 開発者個人別 最終的にdevelopにマージ |
| release | |

<br>

**チェリーピック** … 特定のコミットのみ反映させる<br>

リポジトリにファイルを追加 `git add ファイル名` <br>

空のディレクトリをgit管理に含めるには「.gitkeep」というファイルをディレクトリに格納する<br>

**設定**
```shell
git config --global user.name "○○○○"        #ユーザーネーム設定
git config --global user.email "○○○○@○○○○"  #メールアドレス設定 
git config --global --list                  #リスト表示
git config user.name                        #ユーザーネーム表示
```
<br>

**コミット**
```shell
git commit -m "メッセージ"         # コミットメッセージ
git commit --amend -m "メッセージ" # コミットコメントを修正（直前の）

# 空コミット（ブランチ作成後の初回コミットなど）
git commit --allow-empty -m "メッセージ"
```
<br>

**ログ**
```shell
git log  #ログ確認
```
<br>

**リポジトリの作成**
```shell
cd targetDir     #作成場所のディレクトリ名
git init             # .git サブディレクトリ作成
```
<br>

**ブランチ操作**
```shell
git branch # ブランチ名一覧表示
git branch -r # リモートブランチ一覧表示
```
<br>

**show コミット一覧**
```shell
git show sample_commit_ID --name-only # ファイル名のみの一覧
```
<br>

**revert … コミットを取り消すコミットを作成**<br>
実行後vi状態になるので`:wq`で抜ける
```shell
git revert [コミットID]
```
<br>

**コミットせずに変更を退避**
```shell
git stash # 変更を退避
git stash apply # 直近で退避していた変更をブランチに適用
```
<br>

githubで使っていたコマンド<br>
```shell
# git clone
cd フォルダ位置パス # アップロード等で使う階層より1つ上
git clone https://github.com/アカウント名/リポジトリ名

# 連携
cd フォルダ位置パス
git config user.name "ユーザー名"
git config user.email "メールアドレス"

# リポジトリへアップロード
# ローカルフォルダ .metadata を削除してからアップロード
cd フォルダ位置パス
git add --all
git commit -m "コメント"
git push

# エラーが出た場合
git remote set-url origin http://アカウント名:パスワード@github.com/アカウント名/test

# チーム開発でcloneするときの
git clone https://github.com/ユーザー名/リポジトリ名
```
<br>

**ローカルリポジトリを作成し、リモートへ登録する方法（途中）**<br>
```shell
cd フォルダ位置パス
git init
# ここでソースを配置
git add .
git commit -m "コミットメッセージ"
git checkout --orphan "ブランチ名"
git add .
git commit -m "コミットメッセージ"
git remote add origin https://sample.com/userName/repositorieName.git
git push -u origin "ブランチ名"
```
<br>