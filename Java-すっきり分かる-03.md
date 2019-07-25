<h2>オブジェクト指向（ソフトウェア開発で用いる部品化の考え方）</h2>

<b>部品化のルール</b> … 現実世界に出てくる登場人物の単位でプログラムをクラスに分割<br>
例）受付と口座 `public class Uketsuke{}`　`public class Kouza{}` <br>
<br>
<b>フィールド</b> … クラスブロック内に宣言された変数<br>
<br>
<b>this</b> … 自分自身のインスタンス<br>
例）自分自身のインスタンスの hp フィールドに 100 を代入。<br>
```java
public class Hero{
　int hp ;

　void sleep() {
　　this.hp = 100 ;
　}
}
```

<b>クラス型</b> … クラスを定義することで利用可能になる新しい型<br>
インスタンスは通常、クラス型変数に入れて利用する<br>
複数存在しうる同名インスタンスの中から、特定のインスタンスを識別するため<br>
<br>
<b>インスタンス化（インスタンスの生成）</b> … `クラス名 変数名 = new クラス名() ;` <br>
例）定義されている Hero クラスをインスタンス化 `Hero h = new Hero() ;` <br>
<br>
<b>フィールドへの値の代入</b> … インスタンスのフィールドへ値を代入 `変数名.フィールド名 = 値 ;`<br>
<b>メソッドを呼び出す</b> … `変数名.メソッド名() ;`<br>
<br>
<b>コンストラクタ</b> … インスタンス化で自動実行されるメソッド<br>
コンストラクタと見なされる条件<br>
・ メソッド名がクラス名と完全に等しい<br>
・ メソッド宣言に戻り値が記述されていない（void もだめ）<br>
```java
public class Hero{
　int hp ;

　Hero(){
　　this.hp = 100 ;  // コンストラクタ
　}
}
```
new の際に引数を渡す<br>
```java
// Hero.java
public class Hero{
　Hero(String name){
　　this.name = name;  //  引数の値で name フィールド初期化
　}
}

// Main.java
public class Main{
　public static void main(Strin[] args){
　　Hero h = new Hero("ミナト") ;

　　System.out.println(h.name) ;
　}
}
```
<br>

同一クラスの別コンストラクタを呼び出す方法<br>
`this(引数) ;` を使用する（インスタンスを表す this とは別物）<br>
```java
Hero(string name){
　this.name = name ;
}
Hero(){
　this("ダミー") ;
}
```
<br>

<b>静的フィールド</b> … `クラス名.静的フィールド名` <br>
同じクラスで生成されたインスタンスでフィールドを共有したい場合に使用<br>
フィールド宣言の先頭に `static` <br>
```java
// Hero.java
public class Hero{
　static int money ; // 静的フィールド
}

// Main.java
public class Main{
　public static void main(String[] args){
　　Hero h1 = new Hero();
　　System.out.println(h1.money); // クラス Hero の money を表示
　}
}
```
<br>

<b>静的メソッド</b> … <br>
メソッド自体が各インスタンスではなくクラスに属し呼び出せる `クラス名.メソッド名() ;` <br>
インスタンスにメソッドの分身が準備され呼び出せる `インスタンス変数名.メソッド名() ;` <br>
1つもインスタンスを生み出してない状況でも呼び出せる<br>
静的メソッド内のコードでは static のついてないフィールドやメソッドは利用できない（制約）<br>
```java
// Hero.java
public class Hero{
　static int money ;

　static void setRandomMoney(){  // 静的メソッド
　　Hero.money = (int) ( Math.random() * 1000 ) ;
　}
}

// Main.java
public class Main{
　public static void main(String[] args){
　　Hero.setRandomMoney();  // 静的メソッド呼び出し
　　System.out.println(Hero.money);
　　Hero h1 = new Hero();  // 上と別の方法で同じ静的メソッド呼び出し
　　System.out.println(h1.money);
　}
}
```
<br>

<h2>カプセル化（フィールドやメソッドへのアクセス制御）</h2>

<b>アクセス修飾子</b><br>

| 名前 | アクセス許可範囲 |
----|----
| private | 自分自身のクラス |
| 何も書かない | 自分と同じパッケージに属するクラス |
| protected | 自分と同じパッケージ or 自分を継承した子クラス |
| public | すべてのクラス |

<b>フィールドのアクセス制御</b> … `アクセス修飾子 フィールド宣言 ;` <br>
<b>メソッドのアクセス制御</b> … `アクセス修飾子 メソッド宣言 {…} ;` <br>
<b>アクセス修飾の定石 … フィールドは private , メソッドは public</b><br>
<br>
<b>getter</b> … 別クラスの private フィールドから、メソッドを経由し呼び出す<br>
※メソッド名の最初の3文字を「get」にし、続くフィールド名の頭文字を大文字にする<br>
```java
public 値を取り出すフィールドの型 getフィールド名(){
　return this.フィールド名 ;
}
```

<b>setter</b> … getter とは逆に、特定のフィールドに指定された値を単に代入するだけのメソッド<br>
※メソッド名の最初の3文字を「set」にし、続くフィールド名の頭文字を大文字にする<br>
```java
public void setフィールド名( フィールドの型 任意の変数名 ){
　this.フィールド = 任意の変数名 ;
}
```

<b>Read Only（書き換え禁止 , 読み専用）</b>… setter を使わず、getter のみで作成<br>
<br>
<b>フィールドへのアクセス検査</b> … setter で検査<br>
```java
public void setName(String name){
　if(name == null){  // name　への入力が0文字だった場合
　　throw new IllegalArgumentException
　　("名前がnullである。処理を中断します。");
　}
}
```
<b>クラスへのアクセス制御</b><br>

| 名前 | 記述 | アクセス許可範囲 |
----|----|----
| package private | （何も書かない） | 自分と同じパッケージに属するクラス |
| public | public | すべてのクラス |

<b>非 public クラス（package private）の特徴</b><br>
クラスの名前はソースファイル名と異なってもよい<br>
1つのソースファイルに複数宣言してもよい<br>