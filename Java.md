<b>Java doc</b>
```java
/**
* 説明
* @param 引数（ 自動で入るものと同じ名前で ）
* @return 戻り値
*/
```
<br>

<b>三項演算子</b>
```java
// 変数 code の 値 が 1 なら "red" その他の場合 "blue" を 変数 color に 代入
color = (code == 1) ? "red" : "blue" ;
```
<br>

<b>例外（編集中）</b><br>
`RuntimeException` ･･･ コンパイルエラーとして検出しきれないプログラムのコーディングミス<br>
　・`NullPointerException` ･･･ <br>
　・`NumberFormatException` ･･･ 文字列を数値型に変換しようとした際、文字列の形式が正しくない場合<br>
　・`IndexOutOfBoundsException` ･･･ インデックス (配列、文字列、ベクトルなど) が範囲外<br>
<br>
`Error` ･･･ システム上重大な回復不能な異常<br>
<br>
`Exception` ･･･ 上記2種以外の例外（例外処理の記述必須）<br>
<br>
