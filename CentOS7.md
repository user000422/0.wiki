ここでは <b>PuTTY（ SSHクライアント ）</b> を使います<br>

Job for tomcat.<br>
service failed because the control process exited with error code.<br>
See "systemctl status tomcat.service" and "journalctl -xe" for details.<br>

コメントアウト 1行 … `#` , 複数行 … 始 `<< COMMENTOUT` 終 `COMMENTOUT`<br>
`yum` コマンドの直後に `-y` をつけると、全自動で `yes` になる<br>

`vim` … CentOS7 に 標準でインストールされているエディタ<br>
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
passwd ○○○ # パスワード設定
su - # ユーザー切り替え
```
<br>

<b>firewall</b>
```shell
systemctl status firewalld  # firewall 設定 確認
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

<b>Tomcat</b>
```shell
# Tomcat ダウンロード & インストール（ ver 気をつけてね ）（2019-07 ver 9.0.22）
# https://qiita.com/shimatter/items/441ac14a6890ba093a92

useradd -s /sbin/nologin tomcat # Tomcat用 ユーザー作成

cd /opt # 階層移動
wget http://ftp.riken.jp/net/apache/tomcat/tomcat-9/v9.0.22/bin/apache-tomcat-9.0.22.tar.gz # ダウンロード

tar -xvzf apache-tomcat-9.0.22.tar.gz # 解凍

ln -s /opt/apache-tomcat-9.0.22 /opt/tomcat # 今後発生するVupによるパス差分をシンボリックリンクで吸収しておく

# 環境変数設定
vim /etc/profile # 階層移動しvimで書き換えスタート
export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.171-8.b10.el7_5.x86_64 # Tomcatの起動に利用するJavaを指定する
export JRE_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.171-8.b10.el7_5.x86_64/jre # Tomcatの起動に利用するJavaを指定する
export CATALINA_HOME=/opt/tomcat # Tomcatを解凍した場所を指定する

source /etc/profile # 環境変数設定を反映

/opt/tomcat/bin/version.sh # 環境変数設定反映を確認

vim /etc/firewalld/services/tomcat.xml # Tomcat サービス設定ファイル 新規作成
# 以下をコピペ記述し保存
<?xml version="1.0" encoding="utf-8"?>
<service>
  <short>Apache Tomcat 9</short>
  <description>Apache Tomcat 9</description>
  <port protocol="tcp" port="8080"/>
</service>

# firewall 設定 Tomcat 設定
firewall-cmd --add-service=tomcat --zone=public --permanent # tomcat 遮断解除
firewall-cmd --reload # firewall 再起動

# SELinux無効化
# サーバーとして動作させる際に、予期せぬ制約がかかることが多いので無効化しておく
vim /etc/selinux/config # 階層移動しvimで書き換えスタート
# enforcing を disabled へ 書き換え
SELINUX=enforcing
SELINUX=disabled

reboot # 再起動

getenforce # 再起動後に設定確認

/opt/tomcat/bin/startup.sh # Tomcat 起動
# ブラウザで確認 -> URL -> http://localhost:8080

# Tomcat 自動起動 設定
# 上が記載されていたが下を使う
# vi /etc/systemd/system/tomcat.service # Tomcatサービスファイル新規作成
vim /etc/systemd/system/tomcat.service # Tomcatサービスファイル新規作成
# 以下をコピペ記述し保存
[Unit]
Description=Apache Tomcat 9
After=network.target

[Service]
User=tomcat
Group=tomcat
Type=oneshot
PIDFile=/opt/tomcat/tomcat.pid
RemainAfterExit=yes

ExecStart=/opt/tomcat/bin/startup.sh
ExecStop=/opt/tomcat/bin/shutdown.sh
ExecReStart=/opt/tomcat/bin/shutdown.sh;/opt/tomcat/bin/startup.sh

[Install]
WantedBy=multi-user.target

# 反映
systemctl daemon-reload # 反映

systemctl enable tomcat # 自動起動有効化

chown -R tomcat:tomcat /opt/tomcat # ユーザーグループ tomcat に 変更

reboot # 自動起動設定の確認

systemctl status tomcat # 再起動後にステータスを確認 （active に なっていれば OK）
# ブラウザで確認 -> URL -> http://[IPアドレス]:8080
```
```shell
# 独自でコマンドメモ
systemctl start tomcat # Tomcat 起動
```
<br>

<b>Apache Tomcat 連携</b>
```shell
view /opt/tomcat/conf/server.xml # AJPプロトコルの設定があることを確認
# 下記があれば OK
<Connector port="8009" protocol="AJP/1.3" redirectPort="8443" />

vim /etc/httpd/conf.modules.d/00-proxy.conf # モジュール有効設定（コメントアウトされてたら外す）
# 下記2種類
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_ajp_module modules/mod_proxy_ajp.so

ProxyPass / ajp://localhost:8009/ # Apache httpdのリクエストをすべてtomcatに引き渡す設定

systemctl restart httpd # Apache httpd 再起動
```
<br>

<b>パケットフィルタで接続許可設定（さくらVPSコントロールパネル）</b><br>
web接続する場合「web 80/443」を利用設定する必要がある<br>