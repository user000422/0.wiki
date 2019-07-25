<h1>基本枠</h1>

<b>外側（class block）</b> `public class クラス名{}` ※クラス名は必ず最初大文字<br>
<b>内側（method block）</b> `public static void main{String[] args}{}`<br>
<br>
<b>変数宣言の初期化（変数宣言と同時に値を代入）</b>`型 変数名 = 代入するデータ ;`<br>

```java
int age = 20 ;
```
<b>定数の宣言方法（定数…値の書き換えができない変数）</b><br>
`final 型 定数名 = 代入するデータ ;` ※定数名は全て大文字が主流<br>

```java
final double TAX = 1.08 ;
```
<b>エスケープシーケンス（記号の前に「￥」マークで引用符記号等を表示する）</b><br>
例）出力「記号を表示(")」<br>

```java
System.out.println( "記号を表示(￥")" ) ;
```
<br>
<h1>命令</h1>

<b>画面に文字を出力</b> `System.out.println() ;`<br>
<b>大きい方の値を代入</b> `int 変数名 = Math.max ( 値1 , 値2 ) ;`<br>
<b>文字列を数字に変換</b> `int 変数名 = Integer.parseInt ( 文字列 ) ;`<br>
<b>乱数を発生させる</b> `int 変数名 = new java.util.Random() .nextInt(上限値) ;`<br>
例） 0 から 9 のいずれかが代入される。
```java
int 変数名 = new java.util.Random() .nextInt(10) ;
```
<b>1 行の文字列の入力を受け付ける</b> `String 変数名 = new java.util.Scanner ( System.in ) .nextLine () ; `<br>
<b>1 つの整数の入力を受け付ける</b> `int 変数名 = new java.util.Scanner ( System.in ) .nextInt () ;`<br>
<br>

<h1>IF（分岐）,  WHILE（繰り返し）</h1>

<b>IF</b> `boolean 変数名 = 真偽 ;`　`if ( 変数名 == 真偽 ) {} else {}`<br>
<b>WHILE</b> `boolean 変数名 = 真偽 ;`　`while ( 変数名 == 真偽 ) {} else {}`<br>
※ If や While 文の条件式内でのイコールは関係演算子「 == 等 」を使う<br>

```java
boolean 変数名 = true ;
if (変数名 == true ) {
　System.out.println ("歩く") ;
} else {
　System.out.println ("走る") ;
} 　　　　　　　　　　　　　　　
```
<b>条件式での文字列比較</b> `文字列型の変数名.equals (比較相手の文字列)`<br>
例）もし、s が "晴れ" なら true<br>

```java
if ( s.equals("晴れ") ) {
```
<br>
<b>否定演算子「 ! 」</b><br>
例）もし、age が 10 に等しくないなら true<br>

```java
if ( ! ( age == 10 ) ) {
```
<br>
<h1>FOR（繰り返し）</h1>

`for ( int 変数名 = 0 ; 変数名 < 10 ; 変数名 ++ ) {`<br>
`for ( 初期化処理 = 繰り返し条件 ; 繰り返し時処理 ) {`<br>
<br>
<b>break（繰り返し自体中断）, continue（今回の周だけ中断し次の周へ）</b><br>
```java
for ( int i = 1 ; i < 10 ; i++ ) {
　if ( i == 3 ) {
　break ;
　} 
　System.out.println ( i ) ;
} 　　　　　　　　　　　　　　　
```
<br>
<h1>配列 （イメージは横並びのボックス [ 0 ],[ 1 ],[ 2 ] … ）</h1>
※配列の要素は 0 から始まる<br>

<b>配列変数の宣言</b>　`型[] 配列変数名 ;`</b><br>
<b>要素の作成と代入</b>　`配列変数名 = new 型[ 作成要素数 ] ;`<br>
<b>上記2種を1つに</b>　`型[] 配列変数名 = new 型[ 作成要素数 ] ;`<br>
例）int 型の要素 5 つ代入されている配列 score
```java
int[] score = new int[5] ;
```
<b>配列に代入</b>　`型[] 配列変数名 = { 1 番目の要素に入れる値 , 2 番目の要素に入れる値 … } ;`<br>
例）int 型の要素に値を指定し順番に 3 つ代入されている配列 score<br>
```java
int[] score = { 5 , 10 , 15 } ;
```
<b>配列を for ループで回す</b>　`for ( int i = 0 ; i < 配列変数名.length ; i++ ) {`<br>
<b>★拡張 for 文</b>　`for ( 型 変数名 : 配列変数名 ) {`<br>
```java
int[] score = { 5 , 10 , 15 } ;
for ( int value : score ) {
　System.out.println ( value ) ;
}
```