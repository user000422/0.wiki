<b>ファイルのクラス名を変更した後にJavaソースコードを書き換えていない</b><br>
public class クラス名 { … ;<br>

<b>sql 実行で接続エラーが起きた際に該当データベースを一旦削除する方法</b><br>
xamppを停止し、エクスプローラで該当階層へアクセス<br>
例）c: -> xampp -> mysql -> date<br>
こちらの2種を削除<br>
・データベース名.frm（こちらはない場合も）<br>
・データベース名.ibd<br>
<br>

<b>Struts Problem Report</b>

誤）`private static String url = "jdbc:mysql:localhost/ecsite";`<br>
正）`private static String url = "jdbc:mysql://localhost/ecsite";`<br>

誤）`session.put("loginUser","loginDTO");`<br>
正）`session.put("loginUser",loginDTO);`<br>

誤）`<a href='<s: url action`<br>
正）`<a href='<s:url action`<br>
<br>

<b>GET通信、POST通信 -> 送信 -> 登録名とパスワードが表示されない</b>

<b>Q</b> . TestAction <br>
<b>A</b> . TestDAO -> Line number : 46<br>
誤）`String sql = "select * from users where user_name=? and passwprd=?";`<br>
正）`String sql = "select * from users where user_name=? and password=?";`<br>
訂正後↓のエラーに継続<br>

<b>Q</b> . TestAction <br>
<b>A</b> . TestDAO -> while(rs.next()){} -> Line number : 56<br>
誤）`dto.setUsername(rs.getString("password"));`<br>
正）`dto.setPassword(rs.getString("password"));`<br>

<br>

<b>「404 ○○○.jsp」 The requested resource is not available.</b>

<b>Q</b> . Dispatcher initialization failed<br>
<b>A</b> . `struts.xml` にまだ使われてない action を入れてると起きる<br>
<br>
指摘箇所） 404 buyItemConfirm.jsp<br>
誤） `BuyItemConfirm.jsp`<br>
正） `buyItemConfirm.jsp`<br>
<br>

<b>ボタン押下で遷移しない</b><br>
指摘箇所） No configuration found for the specified action<br>
問題箇所） ○○○.jsp -> &lt;s:form&gt;<br>
誤）`s:form`<br>
正）`s:form action="○○○"`<br>
<br>
問題箇所） LoginAction -> Line number : 44<br>
誤）`public void setLoginUSerId(String loginUserId){`<br>
正）`public void setLoginUserId(String loginUserId){`<br>
<br>

<b>購入情報が表示されない（枠だけある）</b><br>
問題箇所） myPage.jsp -> Line number : 83<br>
誤）`<s:iterator>`<br>
正）`<s:iterator value="myPageList">`<br>
<br>

<b>SQL 接続失敗</b><br>
問題箇所） Create文の最後のデータ列に「,」をつけてた<br>
誤）`password varchar(255),`<br>
正）`password varchar(255)`<br>

check the manual that corresponds to your MySQL server version for the right syntax<br>
to use near 'exists データベース名' at line 1<br>
誤）`create database if exists データベース名;`<br>
正）`create database if not exists データベース名;`<br>
<br>

<b>エラー コンソール表示（ Table ‘テーブル名’ doesn’t exist ）</b><br>
<b>java.lang.NullPointerException </b><br>
<br>
問題箇所） DAO の sql 定義文のテーブル名誤字<br>
誤）`select * from データベース名`<br>
正）`select * from テーブル名`<br>
<br>
誤）`"INSERT INTO monster (name, password, type) VALUES(?,?,?)";`<br>
正）`"INSERT INTO user (name, password, type) VALUES(?,?,?)";`<br>

<h3>■ 数値がどこかの箇所と等しくなってしまう</h3>

問題箇所） Action の session の 設定している名前が等しい箇所と同じに<br>
誤）`int intStrength = Integer.parseInt(session.get("hungry").toString());`<br>
正）`int intStrength = Integer.parseInt(session.get("strength").toString());`<br>

<h3>■ コンソール（警告<br>
No configuration found for the specified action: '' in namespace: ''.<br>
Form action defaulting to 'action' attribute's literal value.</h3>

問題箇所） jsp の form の action="" が 無記入<br>

<b>java.sql.SQLException: Column '○○○' not found.</b><br>
問題箇所）DAO の rs.getString("○○○") が sql のカラム名と不一致<br><br>

<b>出力でSQLから受け取った値が空</b><br>
問題箇所）DAO の SQL文 で 改行してる場合 に 半角スペース を 考慮していない<br><br>

<b>Unknown column 'カラム名' in 'where clause'</b><br>
指摘箇所） test<br>
問題箇所） ○○○.jsp -> &lt;s:form&gt;<br>
誤）`test`<br>
正）`test`<br>