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

**Math … 算術関数クラス**<br>
```java
int number1 = 10;
int number2 = 11;
int maxNumber = Math.max(number1, number2); // maxメソッド 引数の値を比較し大きい方を返す
int minNumber = Math.min(number1, number2); // minメソッド 引数の値を比較し小さい方を返す
```
<br>

**Character …char型のラッパークラス**<br>
```java
Character ch = new Character('A'); // インスタンス生成
ch.charValue(); // 値を返すインスタンスメソッド

boolean result;
result = Character.isDigit(ch.charValue()); // 値が数字か判定
result = Character.isLetter(ch.charValue()); // 値が英文字か判定
result = Character.isLetterOrDigit(ch.charValue()); // 値が英文字もしくは数字か判定
result = Character.isSpaceChar(ch.charValue()); // 値が空白スペースか判定

char sample = Character.toLowerCase(ch.charValue()); // 値を小文字に変換
```
<br>

**String … 文字列クラス**<br>
```java
String str1 = "text"; // new演算子を使わずにインスタンス生成が可能
String str2 = "word";
String str3;
boolean result;
char ch;
int number;

result = str.equals(str2); // 文字列比較
result = str.equalsIgnoreCase(str2); // 文字列比較（大文字と小文字を区別しない）

ch = str1.charAt(0); // 引数のインデックス位置にある文字を返す
number = str1.indexOf("e"); // 引数の文字が最初に現れるインデックス位置を返す
number = str1.indexOf("t", 1); // 第二引数のインデックス位置以降で、第一引数の文字が最初に現れるインデックス位置を返す

str3 = str1.substring(1); // 引数のインデックス位置から最後までの文字列を返す
str3 = str1.substring(0, 2); // 第一引数のインデックス位置から、第二引数のインデックス位置までの文字列を返す
```
<br>


