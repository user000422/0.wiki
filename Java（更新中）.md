**変数の初期化** … 宣言と同時に値を代入<br>
定数名は大文字で設定することが一般的<br>
```java
int age = 10; // 変数宣言（初期化）
final int AGE = 20; // 定数（値の上書き不可）宣言（初期化）
```
<br>

```java
// Mathクラス メソッド 引数の2つの値を比較 ifの代わりにもなる
int max_num = Math.max(a, b); // 変数a、bに代入されている値のうち小さい方を返す
int min_num = Math.min(a, b); // 変数a、bに代入されている値のうち大きい方を返す

// Integerクラス メソッド
String a = "1990"; // 文字列型として 1990 の文字列を変数aに代入
int n = Integer.parseInt(a); // 変数aに代入されている文字列型の文字列をint型に変換
String s = Integer.toString(n); // 変数nに代入されているint型の数字を文字列型に変換
```
<br>

**IF**<br>
ブロック内で宣言された変数はブロックの外では利用できない（スコープ）<br>
※ブロックの内容が1行の場合は波括弧を省略できるが、ミス防止のため推奨されない<br>
```java
if(check == true) { … } // 変数の中身が true と等しい場合
if(check != false) { … } // 変数の中身が false と異なる場合
```
<br>

