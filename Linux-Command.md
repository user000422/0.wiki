# ショートカットキー
| キー | 意味 |
| ---- | ---- |
| vi | コマンド履歴確認 |
| esc | ディレクトリ名候補表示（入力途中でも可能） |

<br>

# コマンド

**ls** … ファイル、ディレクトリの情報表示
```bash
$ ls # 現在いるディレクトリのファイル、フォルダを表示
$ ls /home # 指定ディレクトリのファイル、フォルダを表示

$ ls *sample.txt # ファイル名条件指定
$ ls -l # 詳細表示
$ ls -t # 更新時間順に並べる
$ ls -tl # 更新時間順に詳細表示し並べる
$ ls -I "*sample.txt" # 特定のファイルを除外

$ ll # 「ls -l」の省略記述
```
<br>

**cd** … ディレクトリ移動
```bash
$ cd work # ディレクトリ移動
$ cd /work/2021/ # ディレクトリ移動
$ cd / # ルートディレクトリへ移動
$ cd .. # 1つ上のディレクトリへ移動
```
<br>

**cat** … ファイル閲覧
```bash
$ cat sample.txt # ファイル内容を出力（閲覧）
$ cat > sample.txt # ファイルを新規作成
```
<br>

**touch** … ファイル作成<br>
```bash
touch sample.txt
```
<br>

**diff** … xxxxx
```bash
$ diff sample.txt after.txt # ファイル内容の差分を確認
$ diff -s sample.txt after.txt # ファイル内容の差分を確認し一致していたら「同一」と表示
```
<br>

**pwd** … 今自分がいる階層を表示
```bash
$ pwd
```
<br>

**cp** … コピー
```bash
cp sample.txt newdir #
cp -r sampleDir newDir # ディレクトリごとコピー
cp -p sample/sample.txt newdir # ディレクトリ構造ごとコピー
cp sample/sample.txt . # 現在位置にコピー
```
<br>

**find** … ファイル検索
```bash
$ find /home/abc.dat # ディレクトリを指定しファイルを検索
$ find -name "*abc.dat" # ワイルドカードを使用し、ファイル名で検索
$ find -name "*.dat" -o -name "*.sh" # or検索
```
<br>

**mkdir** … ディレクトリ作成
```bash
$ mkdir sample # フォルダ作成
$ mkdir /tmp/sample # パスを指定
$ mkdir -m 777 sample # パーミッション指定（基本型）
$ mkdir -m 777 `date '+%Y%m%d'`sample # dateコマンドで日付利用したディレクトリを作成
```
<br>

**rm** … ファイル削除
```bash
rm -i sample.txt # 確認して削除
```
<br>

**grep** … xxx
```bash
grep -r 'sampleword' sampleDir/targetfile* # カレント配下の特定ファイル名にgrep
```
<br>

**chmod** … 権限変更<br>
```bash
chmod 777 sample.txt # 777（パーミッション）
```
<br>

**ln** … シンボリックリンク<br>
```bash
ln targetDir sampleLink # 作成
unlink sampleLink # 削除（参照先は削除しない）
```
<br>

**リダイレクト**
```bash
$ ls > sample_log.txt #ファイルに出力
$ ls >> sample_log.txt #上書きせずに追加
```
<br>

**zip**
```bash
# カレントディレクトリに作成
zip -r sample.zip .

# zipファイルを展開（カレントディレクトリに）
unzip sample.zip
```
<br>

**tar** … アーカイブ<br>
`v`オプション（メッセージ表示）は必須<br>
オプションコマンド先頭のハイフンは省略可（タイプ数減少目的に省略推奨）<br>
※オプション`-c`と`-C`は意味が違う
```bash
# アーカイブ作成（基本型）
tar cvf sample.tar sample.txt # 1つ目がtarファイル、2つ目がアーカイブする対象ファイル
tar cvf sample.tar /tmp sample # tmp下のsampleフォルダごとアーカイブ

# アーカイブ展開（基本型）
tar xvf sample.tar # xxx
```
<br>

**vi** … Linuxテキストエディタ
| コマンド | 説明 |
| ---- | ---- |
| vi | 起動 |
| :q! | 変更を保存せず終了 |
| :wq | ファイルを保存し終了 |
| i | 文字入力モード開始 |
| esc | 文字入力モード終了 |
| o（小文字） | 現在行の次の行で文字入力モード開始 |
| O（大文字） | 現在行の前の行で文字入力モード開始 |

**ユーザ切り替え**
```bash
su - oracle # Oracleユーザに切り替え

sudo su # rootユーザに切り替え（パスワードは現在ユーザのパスワードでよい）
sudo vi sample.txt # rootユーザでコマンド実行
```
<br>

**sh** … シェル
```bash
$ sh sample.sh # シェル実行
$ sh sample.sh 2021 # 引数を指定し、シェル実行
```
<br>

**Apache**
```bash
# 再起動
service httpd restart
```
<br>

**ユーザ一覧確認**
```bash
# スペルは passwd で合ってる
cat /etc/passwd
```
<br>

**応用**<br>
```bash
$ xxx # サブディレクトリから特定のファイルを検索
```
<br>
