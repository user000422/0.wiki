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

// 格納でのインターフェース（SAMインターフェース）の選び方
IntBinaryOperator ○○○ = xxx::zzz; // 引数(int, int), 戻り値 int, メソッド名 applyAsInt
IntToLongFunction ○○○ = xxx::zzz; // 引数(int), 戻り値 long, メソッド名 applyAsLong
IntToDoubleFunction ○○○ = xxx::zzz; // 引数(int), 戻り値 double, メソッド名 applyAsDouble
IntConsumer ○○○ = xxx::zzz; // 引数(int), 戻り値 なし, メソッド名 accept
IntSupplier ○○○ = xxx::zzz; // 引数(int), 戻り値 int, メソッド名 getAsInt
IntPredicate ○○○ = xxx::zzz; // 引数(int), 戻り値 boolean, メソッド名 test

// 変数に格納された関数の呼び出し
関数を格納した変数の名前.SAMインターフェースのメソッド名(引数);
```
<br>
