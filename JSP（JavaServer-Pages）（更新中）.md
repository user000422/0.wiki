**テンプレート** … HTMLで書かれた部分 、**スクリプト** … Javaで書かれた部分<br>

**スクリプトレット** … Javaのコードを埋め込む（記述箇所は自由）<br>
1つのJSP内で分けて記述することができ、変数は複数のスクリプトレット内で使用可<br>
```jsp
<% int x = 10, y = 20; %>
<% int z = x + y; %> <%-- 前述の変数の値を保持している --%>
```
<br>

**スクリプト式（単に式と呼ぶことも）** … 変数や戻り値などを出力（セミコロンは不要）<br>
戻り値のないメソッドなどは使用できない
```jsp
<%= sample %> <%-- 変数に代入されている値を出力 --%>
<%= 演算式 %> <%-- 演算結果 --%>
<%= オブジェクト.メソッド() %> <%-- メソッドの戻り値 --%>
```
<br>

**pageディレクティブ** … JSPファイルに関するさまざまな設定<br>
属性は半角スペースで区切ることで複数設定可<br>
`contentType` や `import` がよく使われる属性<br>
EclipseでJSPファイル作成時に自動で書かれる<br>
```jsp
<%@ page 属性名 = "値" %>
<%@ page contentType="text/html; charset=UTF-8" %> <%-- レスポンスのContent-Typeヘッダ --%>
<%@ page import="java.util.ArrayList" %> <%-- インポートするクラス、インターフェース --%>
```
<br>

**JSPコメントと、HTMLコメントについて** … 基本JSPコメント推奨 `<%-- x --%>`<br>
HTMLコメント `<!-- x -->` は、ブラウザから閲覧可能なのでセキュリティに気をつけること<br>

**JSPファイルの実行方法**<br>
**URL** `http://サーバ名/アプリケーション（Webプロジェクト）名/WebContentからのパス` <br>
例） `http://localhost:8080/example/index.jsp`<br>
<br>

**if**
```jsp
<% if(color = red) { %>
  赤色です。
<% } else { %>
  赤色ではないです。
<% } %>
```
<br>

**JSTL**… JSPでよく使われる標準的なカスタムタグをまとめたライブラリ<br>
Webサイトよりダウンロードしたライブラリを `WEB-INF\lib` に格納する
```jsp
<%-- coreタグ定義（プレフィックスは慣習的に「 c 」が使われる）--%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
<!DOCTYPE html>

<c:set var="color" value="red" /> <%-- set 変数宣言（変数名をvarに、値をvalueに） --%>
<c:set var="food" value="<% sample.getFood(); %>" /> <%-- javaのコードも利用可能 --%>
```
<br>

**include** … 共通で使い回せるjspファイルなどを呼び出す<br>
動的includeタグは、終了タグの省略ができないため ` /> ` で終わらせる必要がある
```jsp
<%-- 静的includeタグ インクルード先の内容（Java変数など）を利用できる --%>
<%@ include file="/common.jsp" %>

<!DOCTYPE html>

<%-- 動的includeタグ インクルード先の内容を利用できない --%>
<jsp:include page="/footer.jsp" />
```
<br>

**Eclipceの文法チェックで、エラーの無い箇所にも関わらず文法エラー扱いされてしまう**<br>
該当箇所を `切り取り` -> `貼り付け` -> `上書き保存`<br>

**???**
```jsp
<s:form action="LoginAction"> <!-- LoginAction へフォーム送信 -->
	<s:textfield name="loginUserId" />
	<s:password name="loginPassword" />
	<s:submit value="ログイン" />
</s:form>
```
<br>

<b>iterator</b>　`<s:iterator>`
```jsp
<!--- List に 格納されている値 を 配列数分 表示 --->
<s:iterator value="リスト名">
	test
</s:iterator>
```
<br>

`<s:hidden value="" \><br>
<br>

<b>property</b>　`<s:property />`
```jsp
<!--- ○○○DTO に格納されている Name を 表示 --->
<s:property value="○○○DTO.Name"/>

false の 使い方調査中
```
<br>

<b>checkbox</b>　`<s:checkbox name="" />`<br>
`name`は必須<br>
チェックした場合 `value` の値が送信される（指定がない場合 値`on`が送信される）<br>
```jsp
<!-- 例文 OGNL式でjavaとやり取りする値を設定 -->
<s:checkbox name="○○○" fieldValue='%{productId}' />
```
<br>

<b>if</b>　`<s:if test="">` `<s:elseif test="">` `<s:else>`
```jsp
<!--- session の id が null ではない場合 true --->
<s:if test="#session.id != null"> ･･･ </s:if>

<!--- session.hungry の 値 が 5 の場合 true --->
<s:if test="#session.hungry == 5">

<!--- errorMessage errorMessage2 の どちらかに何か入ってる場合 true --->
<s:if test="errorMessage != '' || errorMessage2 != '' ">
```
<br>

<b>url</b>　`<s:url action="" />`
```jsp
<!--- a クリックで TestAction 起動 --->
<a href='<s:url action="TestAction" />'>こちら</a>
```
<br>

<b>%{ ･･･ }（OGNL式）</b>　`value="%{ ･･･ }"`<br>
%{ ･･･ }をつけないとvalue内の文字列がそのまま表示される<br>
submit クリック後に error で入力欄の入力文字が消えるのを阻止
```jsp
<!--- 入力欄 に session.key の 値 が 表示される --->
<s:textfield name="" value="%{#session.key}">
```
<br>

※エラーJSP画面表示で文字化け<br>
原因：設定で文字コードがUTF-8になっていないため<br>
`ウインドウ` -> `設定` -> `一般` -> `コンテンツ・タイプ` -> `テキスト` -> `JSPビュー`<br>
`デフォルトエンコード`を UTF-8 に<br>
`ウインドウ` -> `設定` -> `Web` -> `JSPファイル`<br>
`エンコード`を UTF-8 に<br>