<b>ここでは PuTTY（ SSHクライアント ）を使います</b><br>

`yum` コマンドの直後に `-y` をつけると、全自動で `yes` になる<br>

<b>基本コマンド</b>
```java
# yum update  // OSを最新の状態にアップデート
# adduser ○○○ // ユーザー新規作成
```
<br>

<b>firewall</b><br>
```java
# systemctl restart firewalld  // 何か変更した時用 firewall 再起動<br>
# firewall-cmd --add-service=http --zone=public --permanent  // http 遮断解除<br>
# firewall-cmd --add-service=https --zone=public --permanent  // https 遮断解除<br>

# firewall  // ポート○○○○番を開ける<br>
# test  // test<br>
```
<br>

<b>MariaDB インストール</b><br>
` # yum install mariadb-server ` … MariaDB<br>
` # systemctl enable mariadb ` … MariaDB 自動起動設定<br>

<b>Java（Java 8 JDK）インストール</b><br>
` # yum install java-1.8.0-openjdk ` … ランタイム<br>
` # yum install java-1.8.0-openjdk-devel ` … 開発環境<br>

<b>Java バージョン確認</b><br>
` # java -version `<br>

<b>Tomcat インストール</b><br>
` # yum install tomcat ` … 考察中<br>

<b>パケットフィルタで接続許可設定（さくらVPSコントロールパネル）</b><br>
web接続する場合「web 80/443」を利用設定する必要がある<br>