**コレクション** ･･･ 複数の要素の集まり<br>
**コレクションフレームワーク** ･･･ コレクションを扱う機能<br>

<b>コレクションフレームワーク</b>
```java
// ArrayList（引数, 戻り値, ローカル変数には極力 List 型を使う）
import java.util.ArrayList;
ArrayList<String> ○○○ = new ArrayList<>(); // String型のデータを扱う
ArrayList<Integer> ○○○ = new ArrayList<>(); // int型のデータを扱う
○○○.add(); // 要素を末尾に追加
○○○.add(int, x); // 要素をint番目に挿入
○○○.set(int, x); // int番目の要素を上書き
○○○.get(int); // int番目の要素を取り出す
○○○.size(); // 格納されている要素数を返す
○○○.isEmpty(); // 要素数が0であるか判定
○○○.contains(); // 指定要素が含まれているか判定
○○○.indexOf(); // 指定要素が何番目にあるか検索
○○○.clear(); // 要素を全て削除
○○○.remove(int); // int番目の要素を削除 

// set … 要素の重複禁止, 順序の概念はない
import java.util.HashSet; // HashSet … 要素の重複禁止, 順序の概念はない
Set<String> ○○○ = new HashSet<>(); // String型のデータを扱う

import java.util.TreeSet; // TreeSet … 要素の重複禁止, 自然順序（String … 辞書順）
Set<String> ○○○ = new TreeSet<>(); // String型のデータを扱う

○○○.add(); // 要素を追加（重複した要素を追加しようとしても無視される）
○○○.size(); // 格納されている要素数を返す
○○○.isEmpty(); // 要素数が0であるか判定
○○○.contains(); // 指定要素が含まれているか判定
○○○.clear(); // 要素を全て削除
○○○.remove(); // 指定要素を削除

// Map … 2つの情報を キー と 値 のペアとして格納するデータ構造
// キーの重複は禁止
// HashMap … 順序の概念はない
// LinkedHashMap … 順序は格納順
// TreeMap … 順序は自然順序（String … 辞書順）
Map<キー, 値> ○○○ = new HashMap<キー, 値>(); // HashMap インスタンス化

○○○.put(キー, 値); // 格納（重複するキーが存在してたら上書き）
○○○.get(キー); // キーに対応する値を取得（なければ null）
○○○.size(); // 格納されているペア数を数える
○○○.isEmpty(); // 要素数が0であるか判定
○○○.containsKey(キー); // 指定データがキーに含まれているか判定
○○○.containsValue(値); // 指定データが値に含まれているか判定
○○○.clear(); // 要素を全て削除
○○○.remove(キー); // 指定要素を削除
○○○.keySet(); // 格納されているキーの一覧を返す

// コレクションフレームワーク ネスト
Map<String, List<String>> ○○○ = new HashMap<>(); // Map の中に List
```
<br>


**List（ java.util.List ）**<br>
複数の要素の順番を保持する（ 配列の代わりとしても使用 ）<br>
配列と違い後から要素数（ 個数 ）を変更することが可能<br>

**ArrayList** … 任意の要素へのアクセスが得意<br>
**LinkedList** … 要素の途中追加や削除が得意<br>

**インスタンス化**<br>
右側ダイアモンド内の型は省略可<br>
```java
List<String> sample = new ArrayList<>(); // String型を使いたい場合
List<Integer> sample2 = new ArrayList<>(); // int型を使いたい場合
List<String> sample3 = new ArrayList<>(Arrays.asList("a", "b", "c")); // インスタンス化時に値を設定
```
<br>

<b>メソッド</b>
```java
// 値の追加
リスト名.add("水"); // 末尾に追加
リスト名.add(1, 2); // 挿入場所の指定,追加する値を指定
リスト名.addAll(他リスト名); // 値を全て追加
リスト名.addAll(Arrays.asList(5, 6, 7)); // 値を全て追加（他Listに依存せず直接追加する値を入力）

リスト名.set(0, "氷"); // 文字列の上書き（ 0番目の要素を"氷"に上書き ）

リスト名.get(2); // 指定位置の要素を取得（ 2番目の要素を指定 ）

リスト名.size() // 要素数を取得

リスト名.contains("abc") // リストに値が含まれているか ※調査中

リスト名.remove(1); // 要素を削除（ 後続の要素は1つ繰り上がる, 複数ある場合は先頭のみ ）
```
<br>

<b>for</b>
```java
for(型名 変数名 : リスト名) // 拡張for文
for(String a : list) // 例）拡張for文
```
<br>

<b>if</b>
```java
if(リスト名.size() >= 1) // リストの要素数を比較

if(リスト名.isEmpty()) // リストが空か（ 空の場合 true ）

if(リスト名.contains("a")) // リストに指定要素が存在するか
```
<br>

<b>例文</b>
```java
private List<Integer> ○○○; // フィールド宣言
○○○ = new ArrayList<Integer>();
for(int i=1 ; i<=5 ; i++){
	○○○.add(i);
}
```
<br>
--------------

<br>
<h2>Map（ java.util.Map ）</h2>

キーに対してキーに紐づく値を保持する<br>
Listのようなインデックスの代わりにキーで要素を識別する<br>

| クラス | nullの可否 | 順番 |
----|----|----
| HashMap | 可能 | 登録順は意識されずに記憶される |
| TreeMap | 可能 | 登録したキーが昇順で記憶される |
| LinkedHashMap | 可能 | 登録した順で記憶される |

<b>インスタンス化方法</b><br>
　`Map< キー , 要素の型 > 変数名 = new HashMap< key , 要素の型 >();`<br>
<b>コンストラクタを要素の型に入れてインスタンス化</b><br>
　`Map< キー , メソッド名 > 変数名 = new HashMap< key , メソッド名 >();`<br>
<br>
<b>pudメソッドで値の記憶</b><br>
　`変数名.put("キー名","値");`<br>
<b>getで要素の取得</b><br>
　`型 変数名 = Map変数名.get("キー");`<br>
　`System.out.println(変数名);`<br>
<b>該当チェック（引数に指定したキーが存在するか）</b><br>
　`if(変数名.containsKey("キー")){ ･･･`<br>
　`if(!変数名.containsKey("キー")){ ･･･`<br>

```java
public void static main(String[] args){
　Map< String , String > map = new HashMap< String , String >();
　map.put("key1","value1");
　map.put("key2","value2");
　map.put("key3","value3");
　String value = map.get("key1"); // map の key1 を取得し代入
　System.out.println(value); // 実行結果 value1

　if(map.containsKey("key1")){ // Map に キー key1 が存在するか
　　System.out.println("key1は存在します"); // 実行結果 key1は存在します
　}
　for(Map.Entry<String, String> e : map.entrySet()){ // 拡張 for 文
　　System.out.println(e.getKey() + ":" + e.getValue());
　}
}
```
<b>for 拡張文（Map の終わりまでループ）</b><br>
　`for( Map.Entry<キー, 要素の型> 変数名 : 処理対象Map名.entrySet() ){ ･･･ }`<br>
<b>for 拡張文処理出力</b><br>
　`System.out.println(for拡張文変数名.getKey());`<br>

<h2>Set</h2>