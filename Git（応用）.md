# Git hooks
Gitのアクションをフックしスクリプトを自動実行する。<br>

Git hooksスクリプトディレクトリ `.git/hooks`<br>
ファイル名の「.sample」を外すとスクリプトとして機能します。<br>
用意されているものと、標準なのに用意されていないものがあります。<br>

| スクリプト | フック |
| --- | --- |
| post-merge | `git merge` `git pull` |

```shell
# post-merge を作成。
touch .git/hooks/post-merge
chmod 775 .git/hooks/post-merge
```
```shell
# post-merge 例 テキストファイルの所有者を変更
#!/usr/bin/sh
chown apache:apache /sample/sample.txt
```
<br>

スクールで使っていたコマンド<br>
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

**ファイル権限変更差分を無視**<br>
ファイルの権限変更を差分として判定してほしくない場合に。<br>
```shell
# 設定確認（デフォルトは「true」）
git config --get --local core.filemode

# 変更（Falseに変更）
git config --local core.fileMode false
```
<br>

**マージ後、そのマージを取り消したくなった**
```shell
git revert -m 1 コミットID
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

**リポジトリを複製する**<br>
```shell
# 複製先のリポジトリを作成しておく
# ローカルに作業用フォルダを作成
# コマンドプロンプトで作業用フォルダに移動
cd sample_dir

# 複製元をミラーcloneする
git clone --mirror https://[複製元リポジトリ]

# 複製したGitに移動
cd [リポジトリ名].git

# 複製先のリポジトリにpush
git push --mirror https://[複製先リポジトリ]

# 作業用フォルダを削除して完了
```
