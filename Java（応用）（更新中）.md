**Integer（ int型変換 ）**<br>
```java
int n = Integer.parseInt(a); // 変数aに代入されている文字列型の文字列をint型に変換
String s = Integer.toString(n); // 変数nに代入されているint型の数字を文字列型に変換
```
<br>

**Math**<br>
```java
// 引数の2つの値を比較 ifの代わりにもなる
int max_num = Math.max(a, b); // 変数a、bに代入されている値のうち小さい方を返す
int min_num = Math.min(a, b); // 変数a、bに代入されている値のうち大きい方を返す
```
<br>

**乱数（ java.util.Random ）**<br>
Math.random は少数値を発生させるため不便<br>
```java
Random r = new Random(); // 必須 Random インスタンス生成

int i = i.nextInt(10); // 0~10 の整数で乱数生成
boolean b = r.nextBoolean();  // 真偽値（true or false）を乱数生成
```
<br>