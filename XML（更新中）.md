<h2>web.xml</h2>

`<display-name>` … プロジェクト名<br>
`<welcome-file-list>` … 最初に表示されるページ指定<br>
```xml
<welcome-file-list>
	<welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```
<br>

`<filter>` … 各プログラム要素を格納<br>
`<filter-name>` … フィルタプログラムの名前<br>
`<filter-class>` … 作成したフィルタプログラムを指定（固定）<br>
```xml
<filter>
	<filter-name>struts2</filter-name>
	<filter-class>org.apache.struts2.dispatcher.ng.filter.StrutsPrepareAndExecuteFilter</filter-class>
</filter>
```
<br>

`<filter-mapping>` … フィルタ処理を適用する条件をURLで指定<br>
`<filter-name>` … `<filter>`で指定した名前を入力<br>
`<url-pattern>` … フィルタ処理が適用されるURL条件、基本は「/*」<br>
```xml
<filter-mapping>
	<filter-name>struts2</filter-name>
	<url-pattern>/*</url-pattern>
</filter-mapping>
```
<br>

`<error-page>` … エラー処理<br>
`<error-code>` … エラーコード指定（ 404等 ）<br>
`<location>` … 遷移先指定<br>
```xml
<error-page>
	<error-code>404</error-code>
	<location>/systemError.html</location>
</error-page>
```
<br>

`<session-config>` … セッションタイムアウト処理<br>
`<session-timeout>` … セッションタイムアウトの時間指定（ 初期 30分 ）<br>
```xml
<session-config>
	<session-timeout>30</session-timeout>
</session-config>
```
<br>

<h2>struts.xml（JavaとJSPの連携）</h2>

`Javaリソース` -> `src`を右クリック -> `新規` -> `その他` -> `XML` -> `XMLファイル`<br>
<b>上部決まり文句</b>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE struts PUBLIC
"-//Apache Software Foundation//DTD Struts Configuration 2.3//EN"
"http://struts.apache.org/dtds/struts-2.3.dtd">
```
<br>

`<constant />` ･･･挙動制御設定<br>
　（value･･･値）<br>
　（name ･･･ 開発者モード"struts.devMode"　本番時"false"）<br>
`<package>` ･･･<br>
　（name ･･･ このプロジェクトで Action クラスを格納するパッケージ名）<br>
　（extends ･･･ 基本"struts-default"固定）</b><br>
`<action>`･･･実行判断<br>
　（name ･･･ アクション名）<br>
　（class ･･･ パッケージ名からの Action クラス名）<br>
　（method ･･･ このアクションが呼び出された時に自動的に実行されるメソッド名（ 基本:execute ））</b><br>
`<result>`･･･ <br>
　（name･･･"success"や"error"）<br>

```xml
<struts>
<constant name="" value="" />
<package name="" extends="struts-default">
<action name="" class="○○○.○○○.アクション名" method="">
	<result name=""> ○○○.jsp </result>
</action>
</package>
</struts>
```

<b>研修中よく使ってた constant 設定</b><br>
`<constant name="struts.devMode" value="true" />`<br>
<b>デフォルトのHTML（jsp）成型設定を解除する</b><br>
`<constant name="struts.ui.theme" value="simple" />`<br>