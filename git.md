**GUI を使う** 起動 `git gui`
<br>

**ディレクトリ操作** <br>
ディレクトリ移動 `cd ディレクトリ名` <br>
ディレクトリ作成 `mkdir プロジェクト名`

リポジトリにファイルを追加 `git add ファイル名` <br>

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
git commit -m "メッセージ"                   #コミットメッセージ
git commit -m "メッセージA" -m "メッセージB"  #コミットメッセージ2つ
git commit --amend -m "メッセージ"           #コミットコメントを修正（直前の）
```
<br>

**ログ**
```shell
git log  #ログ確認
```
<br>

**リポジトリの作成**
```shell
cd ディレクトリ名     #作成場所のディレクトリ名
mkdir ディレクトリ名  #作成するディレクトリ名
cd ディレクトリ名     #今作成したディレクトリ名
git init             # .git サブディレクトリ作成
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

**ローカルでブランチを作成し、リモートへ登録する方法（途中）**<br>
```shell
cd フォルダ位置パス
git init
git add .
git commit -m "コミットメッセージ"

git remote -xxx https://github.com/ユーザー名/リポジトリ名.git

```
<br>