**AutoBoxing AutoUnboxing（ Java5 ）**<br>
ラッパー型とデータ型の型変換の際に変換用メソッドを使わなくても自動で変換してくれる仕様<br>

**Integer（ int型変換 ）**<br>
```java
int n = Integer.parseInt(a); // 変数aに代入されている文字列型の文字列をint型に変換
String s = Integer.toString(n); // 変数nに代入されているint型の数字を文字列型に変換
```
<br>

**日時（ java.util.Date ）**<br>
```java
Date d = new Date(); // インスタンス 現在日時取得
```
<br>

**Math**<br>
```java
// 引数の2つの値を比較 ifの代わりにもなる
int max_num = Math.max(a, b); // 変数a、bに代入されている値のうち小さい方を返す
int min_num = Math.min(a, b); // 変数a、bに代入されている値のうち大きい方を返す
```
<br>

**乱数（ java.util.Random ）**<br>
Math.random は少数値を発生させるため不便<br>
```java
Random r = new Random(); // 必須 Random インスタンス生成

int i = i.nextInt(10); // 0~10 の整数で乱数生成
boolean b = r.nextBoolean();  // 真偽値（true or false）を乱数生成
```
<br>

**setter**<br>
```java
public void setName(String name) {

  // nullが代入されるのを阻止
  if(name == null) {
    throw new IllegalArgumentException
    ("名前がnullなため処理を中断します。");
  }
  this.name = name;
}
```
<br>


<b>if</b>
```java
// String型変数の値（文字列）を比較する場合
if(a.equals("健康")) { … } // equalsメソッド 変数の値（文字列）が「健康」と等しい場合
if(b.equalsIgnoreCase("aA")) { … } // equalsIgnoreCaseメソッド 大文字、小文字を区別せずに比較

if(session.containsKey("キー")) // session に 指定キー が存在してたら

if(○○○.length() < 6) // 文字数 が 6 より小さい場合

if(○○○.equals("")) // 何も入っていない場合

if(○○○.equals(dto.getName())){ ･･･ } // ○○○ と dto に格納されている name が 同じ場合 

// どちらが正しいか調査する必要あり
// session の hungry の 値 を int型 に 変換しその値 が 1 より大きい場合
if((Integer)(session.get("hungry")) >= 1){ ･･･ }
if((Integer)session.get("hungry") >= 1){ ･･･ }

// userInfoDTO に 格納されている loginId を 呼び出しその値 が null の 場合
if(userInfoDTO.getLoginId() == null) { ･･･ }
```
<br>

<b>変換</b>
```java
// map の 値を int へ 変換 +1 して上書き (演算 if == 1 等で動作確認済み)
int intHungry = Integer.parseInt(session.get("hungry").toString());
session.put("hungry", intHungry +1);

// session(map) の 値を int へ 変換 (internous式)
int ○○○ = Integer.parseInt(String.valueOf(session.get("キー")));

// session内 Object型の値を String型へ変換
String ○○○ = session.get("キー").toString();

// session内 Object型の値を String型へ変換
String.valueOf(session.get("○○○"))

// session内 Object型の値を int型へ変換
(int)session.get("○○○")
```
<br>

未検証（session削除）<br>
```java
session.remove("○○○");
```
<br>

**default（ Java8 ）** … デフォルト処理を持つ抽象メソッド<br>
継承先でオーバーライドされなかった場合にデフォルト処理が適用される<br>
```java
default 戻り値 MethodName() {
  // デフォルト処理記述
}
```
<br>

<h2>DB接続クラス</h2>

`MySQL JDBCドライバー` ダウンロード<br>
https://dev.mysql.com/downloads/connector/j/5.1.html<br>
下部 ` Connector/J 5.1.xx ` -> ` Platform Independent ` -> ` Zip Archive `<br>
遷移先のページ下部の「 No thanks, just start my download 」をクリック<br>

util パッケージの内部に作成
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

**import**<br>
`import java.sql.Connection;`<br>

**ドライバロード及び接続設定**<br>
`Class.forName(driverName);` ･･･ ドライバをロード<br>
`con = (Connection) DriverManager.getConnection(url,user,password);` ･･･ データベースに接続<br>

**エラー（ Establishing SSL connection without server's … ）**<br>
SSLをOFFにする設定を追加記述<br>
`jdbc:mysql://localhost:3306/データベース名?autoReconnect=true&useSSL=false`<br>