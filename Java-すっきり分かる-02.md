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