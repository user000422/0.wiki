
<b>パッケージの利用（分類・管理のため）</b><br>
クラスをパッケージに所属させる（コードの先頭） `package 所属させたいパッケージ名 ;` <br>
パッケージ名は小文字を使うのが一般的<br>
パッケージ名は「保有するインターネットドメインを前後逆順にしたもの」から始める<br>
他パッケージのクラスから呼び出すにはパッケージとクラスを示す必要がある<br>
問）. 別パッケージ「 calcap.logics 」に所属している「calcLogic」クラスを呼び出すコード<br>
誤） `int total = CalcLogic.tasu( a, b ) ;` <br>
正） `int total = calcap.logics.CalcLogic.tasu( a, b ) ;` <br>
<br>
<b>import 文</b>を使うことで長いクラス名を省略 `import パッケージ名.クラス名 ; ` <br>
import文 `import calcapp.logics.CalcLogic ;` <br>
省略前 `int total = calcapp.logics.CalcLogic.tasu (a, b) ;` <br>
省略後 `int total = CalcLogic.tasu (a, b) ;` <br>

<h2>API（Application Programing Interface）</h2>

Java では 200 を超えるパッケージ、3500 を超えるクラスが標準で提供されている<br>
