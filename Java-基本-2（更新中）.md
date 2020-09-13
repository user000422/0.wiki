**Exception** … 例外処理<br>
**実行時例外** … NullPointerException等<br>
**非実行時例外（チェック例外）** … FileNotFoundException等<br>
例外処理が必須の例外は、非実行時例外（チェック例外）<br>
```java
try {
  //
} catch (xxx) { // catchは複数定義可
  //
} finally {
  //
}
```
<br>