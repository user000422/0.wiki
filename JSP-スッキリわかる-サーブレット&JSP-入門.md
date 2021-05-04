**サーブレットクラスとJSPを組み合わせてWebアプリケーションを作成することが一般的**<br>

**サーブレットコンテナ** … サーブレットクラスを実行する機能<br>
<b>Apach Tomcat</b> … アプリケーションサーバソフトウェア<br>
**動的Webプロジェクト** … Webアプリケーション<br>
**サーブレットクラス** … ブラウザからのリクエストによって実行されるクラス<br>
**サーブレットクラスの作成**<br>
`動的Webプロジェクトを右クリック` -> `新規` -> `サーブレット`<br>
Javaパッケージ「servlet」※何でもいいはず<br>
クラス名「○○○Servlet」※何でもいいはず<br>
-> `次へ` -> `次へ` -> 継承された抽象メソッド と doGet のみチェック -> `完了`<br>
doGetメソッドの中身（デフォルトの）は削除推奨<br>

**サーブレットクラス doGetメソッド** … リクエストによって実行する処理を記述<br>
HTMLを出力する記述は常に必須<br>
```java
// Java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
throws ServletException, IOException {

	// Content-Typeヘッダ設定 レスポンスのヘッダを指定
	response.setContentType("text/html; charset=UTF-8");
	// HTML出力
	PrintWriter out = response.getWriter();
	out.println("<html>");
	out.println("…");
	out.println("</html>");
}
```
<br>

**サーブレットクラスの実行方法**<br>
サーブレットクラスのURL形式 … `http://サーバ名/アプリケーション名/URLパターン`<br>
例）` http://localhost:8080/example/SampleServlet `<br>
**Webアノテーション** で **URLパターン** を設定<br>
```java
// Eclipseでサーブレットクラスを作成した場合、URLパターンは自動設定される
@WebServlet("/URLパターンはココ")
```
**サーブレット実行方法 1**<br>
ブラウザを起動し、サーブレットクラスのURLを入力しリクエスト（このときアプリケーションサーバを起動しておく必要がある）<br>

**サーブレット実行方法 2**<br>
Eclipseで実行したいサーブレットクラスを右クリック -> `実行` -> `サーバで実行`<br>

**JSP（JavaServer Pages）**… リクエストされるとサーブレットクラスに変換され楽にHTML出力が可能<br>
**JSPファイルの作成**<br>
動的Webプロジェクトを右クリック -> `新規` -> `JSPファイル`<br>
JSPファイルはHTMLの中でJavaのコードを埋め込んで作成する<br>

**フォーム基本型**<br>
method … 登録機能などの送信をする場合は`post`、検索機能などの情報を取得する場合は`get`<br>
URLからのデータ漏洩を防ぎたい場合`post`<br>
submitボタンで入力値を送信<br>
入力値は`name=入力値`の形で送信される（これをリクエストパラメータと呼ぶ）
```jsp
<%-- action属性で送信先 --%>
<form action="送信先" method="post">
  <input type="text" name="name">
  <input type="hidden" name="sampleHidden" value="apple"> <%-- hidden 画面に表示させずにパラメータを送信 --%>
  <input type="submit" value="送信">
</form>
```
<br>

**暗黙オブジェクト** … 宣言せずに利用できるオブジェクト（JSPでも使用可能）<br>
`request`、`session`など
```java
request.setCharacterEncoding("UTF-8"); // エンコード（お約束）
String name = request.getParameter("name"); // request.getParameter フォーム送信したパラメータを取得
```
<br>

**forward（フォワード）** … 別のJSPまたはサーブレットに処理を任せる<br>
**Redirect（リダイレクト）** … 別のJSPやサーブレットやHTMLに処理を任せる（外部アプリケーションも可）<br>
基本はフォワードを使う、別のアプリケーションへ処理を転送する場合のみリダイレクトを使う
```java
// forward
RequestDispatcher dispatcher = request.getRequestDispatcher("/WEB-INF/jsp/sample.jsp");
dispatcher.foward(request, response);

// Redirect
response.sendRedirect("/sample/SampleServlet");
```
<br>

**スコープ** … サーブレットクラスやJSPで共有するインスタンス（基本JavaBeans）の保存領域<br>
**JavaBeans** … 複数の情報をひとつにまとめて保持、JavaやJSPから情報のsetやgetが行われる
```java
// JavaBeans（Serializableを実装する）
public class Monster implements Serializable {
  private String name; // フィールドは必ずカプセル化（private）

  // getter/setter を用意する
  public String getName() {
    return name;
  }
  public void setName(String name) {
    this.name = name;
  }
}
```
<br>

**リクエストスコープ** … リクエストにより生成されレスポンスを返すまで利用できるスコープ<br>
**セッションスコープ** … レスポンス後も（リクエストをまたいで）データを保持できるスコープ<br>
**アプリケーションスコープ** … Webアプリケーションが終了するまで全ユーザが使用できるスコープ<br>
`setAttribute`で同じ属性名が既に存在する場合、上書きする<br>
`getAttribute`でスコープからインスタンスを取得する場合、キャストで型変換する必要がある<br>
セッションの有効期限は基本的にブラウザが閉じられるまで（Cookieを利用しブラウザが閉じられても有効にすることもできる）<br>
セッションスコープ（HttpSessionインスタンス）はブラウザを閉じてすぐは破棄されないため、メモリ不足問題が起きる可能性がある<br>
リクエスト間のみデータを保持したい場合はリクエスト、ブラウザを閉じるまでデータ保持したい場合はセッション<br>
```java
Monster monster = new Monster("キラーマシン", 10);

request.setAttribute("monster", monster); // リクエストスコープにインスタンスを保存
Monster m = (Monster) request.getAttribute("monster"); // リクエストスコープからインスタンスを取得

HttpSession session = request.getSession(); // セッションスコープを取得
session.setAttribute("monster", monster); // セッションスコープにインスタンスを保存
Monster m = (Monster) session.getAttribute("monster"); // セッションスコープからインスタンスを取得
session.removeAttribute("monster"); // セッションスコープからインスタンスを削除
session.invalidate(); // セッションスコープを破棄（ログアウト後処理などで使用）

ServletContext application = this.getServleteContext(); // アプリケーションスコープを取得
application.setAttribute("monster", monster); // アプリケーションスコープにインスタンスを保存
Monster m = (Monster) application.getAttribute("monster"); // アプリケーションスコープからインスタンスを取得
application.removeAttribute("monster"); // アプリケーションスコープからインスタンスを削除
```
<br>

```jsp
<%-- JSP --%>
<%@ page import="samplePackage.Monster" %> <%-- 取得するインスタンスのクラスをインポート --%>
<%
  Monster rm = (Monster) request.getAttribute("monster"); // リクエストスコープからインスタンス取得
  Monster sm = (Monster) session.getAttribute("monster"); // セッションスコープからインスタンス取得
  Monster am = (Monster) application.getAttribute("monster"); // アプリケーションスコープからインスタンス取得
%>
<!DOCTYPE html>
モンスター名は<%= rm.getName() %>です。 <!-- リクエストスコープのデータを使用 -->
```
<br>


