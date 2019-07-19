<b>データベース接続基本型</b>
```java
private DBConnector db = new DBConnector() ;
private Connection con = db.getConnection() ;
```
<br>

<b>try（例外処理）</b><br>
<b>catch</b> ･･･ 例外が発生した場合の処理<br>
　`catch( 例外クラス 変数名 ){ 変数名.実行文 }`<br>
　Exception ･･･ 検査エラー<br>
　SQLException ･･･ SQL（データベース）エラー<br>
　FileNotFoundException ･･･ ファイルが見つからないエラー<br>
<b>catch の実行文</b><br>
　`変数名.printStackTrace();` ･･･ エラー文をコンソールへ出力表示<br>
<b>finally</b> ･･･ 例外発生の有無に関わらず実行する処理<br>
　`finally{ 変数名.close(); }`<br>
<b>throws</b> ･･･ 例外処理を外部に委ねる<br>
　`メソッド名(型 引数名) throws 例外クラス名`<br>
<br>

<h3>java.sql.PreparedStatement（データ格納インターフェース）</h3>

<b>SQL文を定義</b><br>
　`String sql = " "`<br>
　`id = ?` ･･･ 値をセットしたい場合該当箇所を「?」に変更する<br>
<b>実行可能なSQL文に</b><br>
　`PreparedStatement 変数名 = DB接続クラスインスタンス変数名.prepareStatement(sql);`<br>
<b>定義された SQL 文に値をセット</b><br>
　`preparedStatement変数名.set型(何番目, データ名);`<br>
<b>SQL実行</b><br>
<b>java.sql.ResultSet（データ取得用インターフェース）</b><br>
　`ResultSet 変数名 = preparedStatement変数名.executeQuery();`<br>
<b>ResultSet を使ってデータを1行ずつ取得</b> ･･･ 行の終わりまで行くと false を返す<br>
　`ResultSet変数名.next()`<br>
<b>rs(SQL) の情報を型変換し DTO へ格納</b><br>
　`DTOインスタンス名.setデータ名(ResultSet変数名.get型("データ名"));`<br>
```java
// 上部省略
public LoginDTO select(int id, String password)throws SQLException{
　String sql = "select * from testtable where id = ? AND password = ?";
　try{
　　　PreparedStatement ps = con.prepareStatement(sql);
　　　ps.setInt(1, id); // ? へ値をセット
　　　ps.setString(2, password); // ? へ値をセット
　　　ResultSet rs = ps.executeQuery(); // ResultSet へ sql(preparedStatement)代入

　　　if(rs.next()){ // データを1行目から順に取得 終わったら false を返す
　　　　dto.setId(rs.getInt("id"));
　　　　dto.setPassword(rs.getString("password"));
　　　}
　}catch (SQLException e){ // 処理内容
　　e.printStackTrace(); // エラーをコンソールへ出力表示
　}finally{ 
　　con.close(); // DB 接続を閉じる
　}
　return dto;
}
```
<br>

`executeUpdate` ･･･ 更新された件数を返す<br>
<br>

<b>SQL</b>
```java
// SELECT文 ( テーブルA 全件照会 , id と password の 値を後述で設定
String sql = "SELECT * FROM テーブルA WHERE id = ? AND password = ?";

// 更新中 SELECT文 演算( テーブルA 全件照会 , id と password の 値を後述で設定
String sql = "SELECT SUM() FROM テーブル WHERE ";

// SELECT文 演算（ データA と データB を 乗算し 結果 を total という名前で新データ作成
String sql = "SELECT (データA * データB) AS total FROM テーブル … 省略 …";

// INSERT文 カラム名 へ 現在日時 を 登録
String sql = "テーブル名(カラム名) VALUES(NOW())";

// UPDATE文 (
String sql = "UPDATE status SET hungry = hungry+1 , strength = strength+1 WHERE id=1";

// UPDATE文 カラム名 へ 現在日時 を 登録
String sql = "UPDATE テーブル名 SET カラム名 = NOW() WHERE … 省略 …";
```
<br>

<b>throwsしない自己例外処理</b>
```java
try{
	//
}catch(  ){
	//
}try{
	con.close();
}catch(  ){
	//
}
```