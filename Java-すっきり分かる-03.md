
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

