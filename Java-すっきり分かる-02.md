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

<h2>継承（類似するクラスからメンバを受け取り流用）</h2>

`class クラス名 extends 元となるクラス名{}`<br>
　中身には新しく増やすメンバだけを記述<br>
<b>スーパークラス（親クラス）</b>… 継承関係において元となるクラスのこと<br>
<b>多重継承</b> … Java のルールで、複数のクラスを親として子クラスを定義することはできない<br>
<b>オーバーライド</b> … 継承関係で親クラスのメンバを子クラスが上書きすること<br>
※クラス宣言時に final が付けられているクラスは継承不可（String 等は初期で final 付き）<br>
　クラスやメソッドに final を付けることで継承、オーバーライドを禁止にできる `public final void fly(){…`<br>
```java
// Hero.java （親クラス）
public class Hero{
　public void run(){
　　System.out.println("逃げ出した");
　}
}

// SuperHero.java　（子クラス）
public class SuperHero extends Hero{　// 継承宣言
　public void run(){
　　System.out.println("撤退した");　// ここでオーバーライド（親クラスのメンバ上書き）
　}
}
```
<b>継承されたクラスから生まれたインスタンスの扱い</b><br>
　<b>子インスタンス部分</b>（子クラスの部分）, <b>親インスタンス部分</b>（親クラスの部分）<br>
　継承されたインスタンスのメソッドが呼び出された場合、子インスタンス部分が優先される<br>
　<b>親インスタンス部分のフィールドを呼び出す</b>`super.フィールド名`<br>
　<b>親インスタンス部分のメソッドを呼び出す</b>`super.メソッド名（引数）`<br>
<br>
<b>すべてのコンストラクタは、その先頭で必ず内部インスタンス部のコンストラクタを呼び出さなければならない</b><br>
`super(引数);` …（親クラスのコンストラクタ呼び出し）が記述なしでも強制で挿入される<br>
　※引数のないコンストラクタは呼び出せない<br>
```java
// Hero.java （継承元
public class Hero{
　public Hero(){
　　System.out.println("Heroのコンストラクタ");
　}
}

// SuperHero.java （Heroを継承したクラス
public class SuperHero extends Hero{
　public SuperHero(){
　　// super();  記述なしでもこれが強制挿入される
　　System.out.println("SuperHeroのコンストラクタ");
　}
}

// Main.java （SuperHeroインスタンスを生み出す
public class Main{
　public static void main(String[] args){
　　SuperHero sh = new SuperHero();  // ここでSuperHeroをインスタンス化しコンストラクタを呼ぶ
　}
}

// 実行結果
// Heroのコンストラクタ
// SuperHeroのコンストラクタ
```

<b>is-a（子クラス is-a 親クラス）</b>… 子クラスは親クラスの一種である<br>
is-a の関係にない場合継承を使ってはいけない 例)Houseクラス（家情報）と、Itemクラス（道具情報）<br>

<h2>抽象クラス</h2>

<b>詳細未定メソッド（抽象メソッド）を含むクラスの宣言</b> `アクセス修飾子 abstract class クラス名{}`<br>
<b>詳細未定メソッド（抽象メソッド）</b>`アクセス修飾子 abstract 戻り値 メソッド名(引数リスト) ;`<br>
　メソッド内部の処理を記載しない場合の記述方法<br>
※抽象クラスは制約で new によるインスタンス化が禁止される<br>
```java
public abstract class Character{
　String name;
　public void run(){
　　System.out.println(this.name + "は逃げ出した。");
　}
　public abstract void attack(Matango m);
}
```

<b>抽象メソッドを含むクラスを継承したクラスは抽象メソッド部分をオーバーライドしなければならない（その子クラスがインスタンス化できなくなるから）</b><br>
<br>
<b>インターフェース（抽象すぎる抽象クラス）</b> `アクセス修飾子 interface インターフェース名`<br>
※インターフェース制約（抽象メソッドしか持たない）,（基本的にフィールドを持たない）<br>
※インターフェース内で宣言されたメソッドは自動的に public かつ abstract になる<br>
※public static final が付いた定数宣言は可能（定数宣言で自動的に付く）<br>
```java
public interface Test{ // インターフェース宣言
　void run(); // 抽象メソッド（ public abstract を省略しても自動で付く
　double PI = 3.1415 ; // フィールド宣言すると自動で public static final 化される
}
```

<b>インターフェースを継承（実装）</b>`アクセス修飾子 class クラス名 implements インターフェース名{}`<br>
<b>多重継承（実装）</b>`アクセス修飾子 class クラス名 implements インターフェース名A , インターフェース名B{}`<br>

| 継承元 | 継承先 | 使用するキーワード | 使用するキーワード |
----|----|----|----
| クラス | クラス | extends | 1つ |
| インターフェース | クラス | implements | 1つ以上 |
| インターフェース | インターフェース | extends | 1つ以上 |

<b>デフォルト実装付き抽象メソッド</b> `default 戻り値 メソッド名(引数) { 処理のデフォルト実装 }`<br>
Java8 から使えるようになった新機能<br>

<h2>多態性</h2>

<b>インスタンス化は左辺と右辺が同じ型でなくても可</b><br>
イメージ `箱の型 変数 = new 中身の型();` 絵に描いてみて嘘にならないインスタンス（is-a の関係性）のみ許される<br>
<b>箱の型</b> … どのメソッドを呼べるかを決定する<br>
<b>中身の型</b> … メソッドが呼ばれたらどう動くかを決定する<br>
<b>抽象クラスやインターフェースはインスタンス化できないが、型は利用可能</b><br>
```java
Character c = new SuperHero(); // キャラクターだが中身はスーパーヒーロー
```
<b>ダウンキャスト</b> … 型違いインスタンスの中身の型を強制的に使う<br>
キャスト演算子で強制型変換<br>
※is-a の関係にないダウンキャストはエラーになる（ClassCastException）<br>
```java
Character c = new SuperHero();
SuperHero s = (SuperHero) c ; // キャストで強制的に中身の型を SuperHero に
```