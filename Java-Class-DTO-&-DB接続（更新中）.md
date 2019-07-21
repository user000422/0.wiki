<h2>DTO</h2>

```java
public class ○○○DTO {

　private String password ; //テーブルカラムに対応したフィールド変数を宣言。

　//フィールド変数に対応した getter , setter を定義。
　public String getPassword() {
　　return password ;
　}
　public void setPassword(String password) {
　　this.password = password ;
　}
}
```
<br>

<h2>DB接続クラス</h2>

MySQL JDBCドライバー
<br>
<h2>ダウンロード</h2>
「https://dev.mysql.com/downloads/connector/j/5.1.html」<br>
下部の Connector/J 5.1.xx の箇所<br>
「Platform Independent」を選択<br>
Zip Archive版をダウンロード<br>
遷移先のページ下部の「No thanks, just start my download」をクリック<br>

util パッケージの内部に作成<br>

```java
// フィールド宣言
private static String driverName = "com.mysql.jdbc.Driver" ;
private static String url = "jdbc:mysql://localhost/データベース名" ;
private static String user = "sql接続のユーザー名（基本は：root）" ;
private static String password = "sql接続のパスワード" ;
```

```java
　　　　　// 例外処理
	public Connection getConnection(){
		Connection con = null ;
		try{
			Class.forName(driverName);
			con = (Connection) DriverManager.getConnection(url, user, password);
		}catch (ClassNotFoundException e){
			e.printStackTrace();
		}catch (SQLException e){
			e.printStackTrace();
		}
		return con;
		}
```

<b>import</b><br>
`import java.sql.Connection;`<br>

<b>ドライバロード及び接続設定</b><br>
`Class.forName(driverName);` ･･･ ドライバをロード<br>
`con = (Connection) DriverManager.getConnection(url,user,password);` ･･･ データベースに接続<br>

<b>try（例外処理）</b><br>
`catch(ClassNotFoundException e)` ･･･ クラスが見つからない例外<br>
`catch(SQLException e)` ･･･ データベース処理に関する例外<br>
`e.printStackTrace();` ･･･ エラー履歴を表示<br>

<b>エラー（ Establishing SSL connection without server's … ）</b><br>
SSLをOFFにする設定を追加記述<br>
`jdbc:mysql://localhost:3306/データベース名?autoReconnect=true&useSSL=false`<br>