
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
<br>

<h2>日時</h2>

<b>java.util.Date（日時の情報を扱うクラス）</b><br>
`Date 変数名 = new Date();` … 現在日時を持つ Date インスタンスを生成<br>
`Date 変数名 = new Date(long 値);` … 指定日時（long値）を持つ Date インスタンスを生成<br>
<br>
<b>java.util.Calendar（特定の日付や指定した年月日時分秒を操作するクラス）</b><br>
`Calendar 変数名 = Calendar.getInstance();` … getInstanceメソッドを呼びオブジェクト生成<br>
`Calendar型変数名.setTime(Date型変数名)` … Date から取得した日時を Calendar へセット<br>
`int 変数名 = Calendar型変数名.get(Calendar.対応した年月日時分秒の記述);` … Calendarから 日時情報を取得（get）<br>
<br>
<b>java.text.SimpleDateFormat（日付のフォーマットを設定するクラス）</b><br>
`SimpleDateFormat 変数名 = new SimpleDateFormat(書式文字列);` … 日時フォーマット設定インスタンスを生成<br>
`String 変数名 = 変数名.format(Date型変数名);` … 現在日時を指定したフォーマットに<br>
書式文字列 … (yyyy … 年),(MM … 月),(dd … 日) 等<br>
```java
import java.util.Date; // 利便性のため import
import java.util.Calendar; // 利便性のため import
import java.text.SimpleDateFormat; // 利便性のため import
public class Main{
　public static void main(String[] args){
　　Date now = new Date(); // 現在日時を取得
　　Calendar c = Calendar.getInstance(); // 現在年月日オブジェクト生成
　　c.setTime(now); // 現在年月日で書き換え（set
　　int y = c.get(Calendar.YEAR); // 変数 y に現在年月日の"年"を呼び出し代入
　　System.out.println("今年は" + y + "年です");

　　// 年月日時分秒をフォーマット設定
　　SimpleDateFormat f = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
　　String s = f.format(now); // s に現在の Date を設定したフォーマットで代入
　　System.out.println("s");
　}
} 
```

<b>暗黙の継承</b> … クラス定義の際に extends で親クラスを指定しなければ java.lang.Object を親クラスとして継承したと見なされる<br>
```java
public class Hero // ここに extends Object //
```
<b>Objectクラス</b> … 全てのクラスの祖先のクラス<br>
全てのクラスは Object から equals() や toString() を継承している<br>
`.equals()` … あるインスタンスと自分自身が同じか調べる<br>
`.toString()` … 自分自身の内容の文字列表現を返す<br>
Object型の変数はあらゆる参照型のインスタンスを格納できる（データ型は不可）<br>
<br>
<b>ラッパークラス</b> … 基本データ型に対応したクラス<br>
機能1 : 便利なメソッドの提供<br>
　例）`parseInt()`… Integerクラスのメソッド、数字の文字列を int 型に変換する機能<br>
機能2 : 基本データ型の情報をインスタンスとして扱えるようにする<br>
　API に基本データ型を扱えない制約があるものへの対策で使用<br>
　Java5 以降の新機能で int -> integer 等への変換は自動で行われるようになっている<br>
<br>

<h2>例外処理</h2>

<b>文法エラー（syntax error）</b>… 文法の誤り（コンパイルエラー） 例）セミコロン記述忘れ<br>
<b>実行時エラー（runtime error）</b>… 実行中の異常 例）存在しないファイルのオープン<br>
<b>論理エラー（logic error）</b>… 実行結果が想定外 例）計算結果がおかしい<br>
<br>
<b>try-catch 文</b> … try ブロック内を実行中に例外発生で catch ブロックに移行<br>
`try{ 実行される文 } catch( 例外クラス 変数名 ){ 例外発生時に実行される文 }`<br>
<br>
<b>例外クラス</b><br>
<b>Error 系例外</b> … 回復の見込みがない致命的な状況（catch不必要）<br>
OutOfMemoryError … メモリ不足<br>
ClassFormatError … クラスファイル破損<br>
<br>
<b>Excption 系例外</b> … 発生を想定して対処を考える必要のある状況<br>
IOException … ファイル等の読み書き不可<br>
ConnectionException … ネットワーク接続エラー<br>
<br>
<b>RuntimeException 系例外</b> … 常に発生を想定すべきとまではいえない状況<br>
NullPinterException … 変数が null です<br>
ArrayIndexOutOfBoundsException … 配列の添字が不正<br>
<br>
<b>チェック例外（checked exception）</b>… コンパイルで例外処理文の有無をチェックされる<br>
<b>Exception 系例外</b>が発生しそうな状態は try-catch 文必須（無いとエラー）<br>
```java
try{
　FileWriter fw = new FileWriter("date.txt"); // FileWriter は IOException 必須
　}catch (IOException e){
　　System.out.println("エラーが発生しました。");
　}
}
```
<b>try-catch 文必須かどうか確認する方法</b><br>
API リファレンスで確認<br>
引数リストの後に `throws 例外クラス名` の記述があれば Exception 系例外の発生可能性有り<br>
<br>
<b>変数 e （例外インスタンス）</b>… 詳細情報が格納されエラー処理を行える<br>
`e.getMessage()`… 例外状況のエラーメッセージを取得<br>
`e.printStackTrace()`… 内容をコンソールに出力表示<br>
<br>
<b>2種類例外処理を記述する際は catch 文の後にもう一度 catch 文を記述</b><br>
同じ処理を指定する場合1つにまとめることも可能<br>
例）`}catch(IOException | NullPointerException e){ … }`<br>
<br>
ザックリと例外を指定することも可能<br>
`catch(Exception e){ … }` これで Exception 系例外を全て catch<br>
<br>
finally … 例外があってもなくても必ず処理を実行する方法<br>
`try{ … }catch(){ … }finally{ 例外があってもなくても実行する処理 }`<br>
`変数名.close();`ファイルアクセス , データベース接続 , ネットワーク接続等の終わりに閉じる際に必須<br>
<br>
<b>`finally{変数名.close();}` 処理を自動で呼ぶ方法</b> … Java7 移行の新機能<br>
try の直後の（）内に記述したものは自動で close(); される<br>
例）`try(FileWriter fw = new FileWriter("date.txt");){ … }catch{ …`<br>
<br>
<b>throws（スロー宣言）</b>例外処理を呼び出す側へ委ねる<br>
`アクセス修飾子 戻り値 メソッド名(引数リスト) throws 例外クラス{ … }`<br>
```java
public static void sub() throws IOException{
　FileWriter fw = new FileWriter("date.txt");
}
```
<br>
<b>例外を発生させる</b><br>
<b>例外的状況の報告</b>`throw 例外インスタンス`<br>
<br>
<b>オリジナルの例外クラスを定義</b> … 既存の例外クラスを継承して作る<br>
例）`public class オリジナル例外クラス名 extends Exception{ …`<br>
<br>

<h2>ストリーム</h2>

<b>ファイルやWebページを少しずつ読み込むこと</b><br>
<b>java.io.FileReader</b> … `read()`メソッドを呼ぶたびに1文字ずつ文字を読む<br>
<b>java.io.FileWriter</b> … `write()`メソッドを呼ぶたびに1文字ずつ文字を書く<br>
```java
String filename = "c://test.txt"; // ファイルを開く

FileReader fr = new FileReader(filename); // 読む宣言
char c1 = (char) fr.read(); // 最初の1文字を読む
char c2 = (char) fr.read(); // 次の1文字を読む

FileWriter fw = new FileWriter(filename);　// 書く宣言
fw.write('そ'); // 最初の1文字を書く
fw.write('れ'); // 次の1文字を書く
// 本番では import と 例外処理 と 閉じる処理 をすること
```
<br>

<b>Web ページを取得（インターネットへアクセス）する方法</b><br>
<b>java.io.InputStream</b> … `openStream()`メソッドで Web 上のページをストリーム<br>

