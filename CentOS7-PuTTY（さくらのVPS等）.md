<b>ここではPuTTYを使います</b>

<b>PuTTY</b> … SSHクライアント（ SSH通信ができる専用のソフトウェア ）<br>

<b>OSを最新の状態にアップデート</b><br>
` # yum update `<br>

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