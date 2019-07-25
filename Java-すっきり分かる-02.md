<h2>メソッドについて</h2>
<b>位置や数に関係なくメソッドは必ず main から実行される</b><br>

<b>定義</b>　` public static 戻り値の型 メソッド名 (引数リスト) { メソッドが呼び出されたときに実行される具体的な処理 } ` <br>
<b>メソッド呼び出し</b>　` メソッド名 (引数リスト) ; ` <br>
<b>引数</b> ・・・ 値を渡し、メソッドを呼び出す<br>
<br>
例）引数 "晴れ" を渡し、呼び出す。
```java
public class Test {
　public static void main (String[] args) {
　　hello( "晴れ" ) ;
　}
　public static void hello(String weather) {
　　System.out.println ( "おはよう、今日は" + weather + "ですね") ;
　}
}
```
引数の値を複数渡す場合はカンマで区切る` メソッド名 ( 値A, 値B, 値C ) ; `

<h2>戻り値（呼び出されたメソッドから呼び出し元へ返すデータ）</h2>

値の戻し方 `return 戻り値 ;` <br>
メソッドを呼び出し、戻り値を受け取る `型 変数名 = メソッド名 (引数リスト) ;`

```java
public class Main{
　public static int add(int x, int y){
　　int ans = x + y ;
　　return ans ;
　}
　public static void main(String[] args){
　　int ans = add(100, 10) ;
　　System.out.println("100 + 10 = " + ans) ;
　}
}
```
return はメソッドの終了も行うので return文の後に書いた処理は実行できずエラーになる<br>

<h2>オーバーロード（同じ名前のメソッドを複数定義）</h2>
仮引数の型や個数が異なれば同じ名前のメソッドを複数定義することができる<br>

```java
public Class Main{
　public static int add(int x, int y){
　　return x + y ;
}
　public static int add(int x, int y, int z){
　　return x + y + z ;
}
　public static void main(String[] args){
　　System.out.println("10+20=" + add( 10, 20 ));
　　System.out.println("10+20+30" + add( 10, 20, 30 ));
　}
}
// 実行結果
// 10+20=30
// 10+20+30=60
```
<h2>コマンドライン引数（プログラム起動時の追加情報）</h2>

`java プログラム名 引数リスト(半角スペース区切り)`<br>
プログラム起動時に指定したコマンドライン引数が、JVM によって配列に変換され、メソッド起動時に渡される<br>
```java
>java Main 晴 雨 雲
public static void main(String[] args)
// main配列[0]に"晴",[1]に"雨",[2]に"雲"が格納される。
```

<h2>複数クラスで構成</h2>

他クラスから呼び出すにはクラスを示す必要がある<br>
誤） `int total = tasu( a, b ) ;` <br>
正） `int total = CalcLogic.tasu( a, b ) ;` <br>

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
