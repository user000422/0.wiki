**Exception** … 例外処理<br>
**実行時例外** … NullPointerException等<br>
**非実行時例外（チェック例外）** … FileNotFoundException等<br>
例外処理が必須の例外は、非実行時例外（チェック例外）<br>
**try** … 例外をスローする処理<br>
**catch** … 例外に対する処理（引数に例外クラスを記述）（複数定義可）（最初に見つかった例外クラスの処理のみ実行）<br>
**finally** … 例外発生の有無に関わらず実行する処理（内部で例外処理も可）<br>

**ラッパークラス**<br>
プリミティブ型（基本データ型）を文字列に変換したりその逆もできる<br>
```java
int number = 100;
String text = Integer.toString(number); // IntegerのtoStringメソッドで文字列に変換

String text = "100";
int number = Integer.parsInt(word); // IntegerのparsIntメソッドで数値に変換
```
<br>