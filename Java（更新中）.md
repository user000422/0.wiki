**変数の初期化** … 宣言と同時に値を代入<br>
定数名は大文字で設定することが一般的<br>
```java
int age = 10; // 変数宣言（初期化）
final int AGE = 20; // 定数（値の上書き不可）宣言（初期化）
```
<br>

```java
// Math.maxメソッド 引数の2つの値を比較し大きい値を求める
int max_num = Math.max(a, b); // 変数a、bに代入されている値を比較

// parseIntメソッド 文字列を数字に変換
String a = "1990"; // 文字列型として 1990 の文字列を変数aに代入
int num = Integer.parseInt(a); // 変数aに代入されている文字列型の文字列を数字に変換
```