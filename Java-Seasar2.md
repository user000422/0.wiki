# 概要
サポート終了 2016年9月26日<br>

SpringやStrutsと異なり、小規模で柔軟性が求められる開発現場で利用される。<br>
機能が豊富であり、設定ファイルの記述量が少ない。<br>
DI（依存性注入）やAOP（アスペクト指向プログラミング）といった技術を提供<br>
アノテーションを用いた記述などを活用すれば、従来のXMLファイルに比べて記述量を大幅に減少できます。<br>

**■DI（Dependency Injection）**<br>
クラスに必要な情報をクラス内で生成して持つのではなく、アノテーションやxmlファイルなどを使って外から設定することを注入と言います。<br>

**■AOP（Aspect Oriented Programming）**<br>
Javaは多重継承が許されていません。<br>
共通できる処理でも個々のクラスに書かなければならない場合があります。そのような場合に、共通メソッドをアノテーションで注入していく。<br>

<br>

**■公式チュートリアル**<br>
https://sastruts.seasar.org/tutorial.html<br>

<br>

# 構成
src配下を基底とする。<br>
必ずしもこれではない。ディレクトリ名等はほとんどの場合は同じ。<br>

| パス | 説明 |
| --- | --- |
| `main/java` | java |
| `main/webapp/WEB-INF/view` | view（JSP等） |

| ファイル | 説明 |
| --- | --- |
| `main/webapp/WEB-INF/web.xml` | webアプリケーション設定 |

<br>

# プログラム

# Action
**■実行メソッド**<br>
戻り値は「string」、アノテーション「@Execute」が必須。<br>
```java
@Execute
public String SampleFunction() {
  return '/sample.jsp'; // returnは遷移先のパス
}
```
<br>

**■【アノテーション】Resource**<br>
DataSourceやDAO等のコンポーネントを参照。<br>
フィールドまたはsetメソッドに設定する。<br>
```java
@Resource
private SampleDao sampleDao; // フィールド

public String SampleFunction() {
  this.sampleDao.insertData(sampleData); // DI使用（例は新規レコードINSERT）
}
```
<br>

■Beans
```java
// プロパティのコピー
Beans.copy(src, dest).execute(); // 第1引数:コピー元、第2引数:コピー先
```
<br>