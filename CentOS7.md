ここでは <b>PuTTY（ SSHクライアント ）</b> を使います<br>

コメントアウト 1行 ･･･ `#` , 複数行 ･･･ 始 `<< COMMENTOUT` 終 `COMMENTOUT`<br>
`yum` コマンドの直後に `-y` をつけると、全自動で `yes` になる<br>
<br>

<b>ディレクトリ</b><br>
https://qiita.com/uhooi/items/c1388f8d803641bfb8f3
```shell
/opt # アプリケーションソフトウェアパッケージのインストール先
/usr # 全ユーザーが使用するアプリケーションソフトウェアやライブラリ群
/usr/bin # 一般ユーザー向けの基本でないコマンド群(perl, openssl など)
/usr/lib # /usr/bin/ や /usr/sbin/ にある基本コマンドの実行に必要なライブラリ群
```
<br>

<b>基本コマンド</b>
```shell
yum update  # OSを最新の状態にアップデート
adduser ○○○ # ユーザー新規作成
```
<br>

<b>firewall</b>
```shell
systemctl restart firewalld  # 何か変更した時用 firewall 再起動
firewall-cmd --add-service=http --zone=public --permanent  # http 遮断解除
firewall-cmd --add-service=https --zone=public --permanent  # https 遮断解除

test  # ポート○○○○番を開ける
test  # test
```
<br>

<b>MariaDB</b>
```shell
yum install mariadb-server # MariaDB インストール
systemctl enable mariadb # MariaDB 自動起動設定
```
<br>

<b>Java（Java 8 JDK）</b>
```shell
yum install java-1.8.0-openjdk # ランタイム インストール
yum install java-1.8.0-openjdk-devel # 開発環境 インストール
java -version # Java バージョン確認
```
<br>

<b>Tomcat インストール</b><br>
` # yum install tomcat ` … 考察中<br>

<b>パケットフィルタで接続許可設定（さくらVPSコントロールパネル）</b><br>
web接続する場合「web 80/443」を利用設定する必要がある<br>