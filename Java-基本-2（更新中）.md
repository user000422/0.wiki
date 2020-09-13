**Exception** … 例外処理<br>
**実行時例外** … NullPointerException等<br>
**非実行時例外（チェック例外）** … FileNotFoundException等<br>
例外処理が必須の例外は、非実行時例外（チェック例外）<br>
**try** … 例外をスローする処理<br>
**catch** … 例外に対する処理（引数に例外クラスを記述）（複数定義可）<br>
**finally** … 例外発生の有無に関わらず実行する処理<br>
```java
try {
  //
} catch (IOException ioe) {
  //
} finally {
  //
}
```
<br>