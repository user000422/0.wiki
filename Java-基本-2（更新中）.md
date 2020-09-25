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

boolean bool1 = str.equals(str2); // 文字列比較
boolean bool2 = str.equalsIgnoreCase(str2); // 文字列比較（大文字と小文字を区別しない）

char ch1 = str1.charAt(0); // 引数のインデックス位置にある文字
int number1 = str1.indexOf("e"); // 引数の文字が最初に現れるインデックス位置
int number2 = str1.indexOf("t", 1); // 第二引数のインデックス位置以降で、第一引数の文字が最初に現れるインデックス位置

String str3 = str1.substring(1); // 引数のインデックス位置から最後までの文字列
String str4 = str1.substring(0, 2); // 第一引数のインデックス位置から、第二引数のインデックス位置までの文字列

String str5 = str1.concat(str2); // 引数の文字列を最後尾に連結
String str6 = str1.replace('t', 'T'); // 第一引数を第二引数に置換
String str7 = str1.toLowerCase(); // 全て小文字に変換
String str8 = str1.trim(); // 先頭と末尾の空白を削除
```
<br>

**StringBuffer … 文字列バッファクラス**<br>
replaceメソッドは置換前と後の文字列が同じでなくても問題ない<br>
```java
StringBuffer sb1 = new StringBuffer(); // 16文字分のバッファを生成
StringBuffer sb2 = new StringBuffer(20); // 引数の文字分のバッファを生成
StringBuffer sb3 = new StringBuffer("Test"); // 引数の文字列を持つバッファを生成

// 文字列操作 StringBufferメソッド
sb3.append(" Word"); // 引数の文字列を最後尾に追加
sb3.insert(3, " Sample"); // 第一引数のインデックス位置を先頭に、第二引数の文字列を追加
sb3.delete(3, 10); // 第一引数のインデックス位置から、第二引数のインデックス位置1つ前までの文字列を削除
sb3.deleteCharAt(0); // 引数のインデックス位置にある文字を削除
sb3.replace(0, 3, "Tes"); // 第一引数のインデックス位置から、第二引数のインデックス位置1つ前までの文字列を、第三引数の文字列に置換
sb3.setCharAt(1, "E"); // 第一引数のインデックス位置の文字を、第二引数の文字で置換
```
<br>


