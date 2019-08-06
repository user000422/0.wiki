<b>enum</b> … 列挙型（指定種類の値のみ入れることができる）
```java
enum ○○○ {
	AAA, BBB, CCC; // 列挙子（値）
}
```
<br>

<b>function</b> … 関数
```java
// 変数へのメソッド参照の格納
変数名 = クラス名::そのクラスの静的メソッド名;
変数名 = インスタンス変数名::そのインスタンスのメソッド名;

// 格納でのインターフェースの選び方
IntBinaryOperator ○○○ = xxx::zzz; // 引数(int, int), 戻り値 int
IntToLongFunction ○○○ = xxx::zzz; // 引数(int), 戻り値 long
IntToDoubleFunction ○○○ = xxx::zzz; // 引数(int), 戻り値 double
IntConsumer ○○○ = xxx::zzz; // 引数(int), 戻り値 なし
IntSupplier ○○○ = xxx::zzz; // 引数(int), 戻り値 int
IntPredicate ○○○ = xxx::zzz; // 引数(int), 戻り値 boolean
```
<br>
