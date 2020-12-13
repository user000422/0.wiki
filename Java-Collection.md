**コレクション** ･･･ 複数の要素の集まり<br>
**コレクションフレームワーク** ･･･ コレクションを扱う機能<br>

```java
// 後でこれらは下部にうまく入れ直すこと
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


<h2>List（ java.util.List ）</h2><br>
複数の要素の順番を保持する（ 配列の代わりとしても使用 ）<br>
配列と違い後から要素数（ 個数 ）を変更することが可能<br>

**ArrayList** … 任意の要素へのアクセスが得意<br>
**LinkedList** … 要素の途中追加や削除が得意<br>

**インスタンス化**<br>
右側ダイアモンド内の型は省略可<br>
```java
// ArrayList（引数, 戻り値, ローカル変数には極力 List 型を使う）
List<String> sample = new ArrayList<>(); // String型
List<Integer> sample2 = new ArrayList<>(); // int型
List<String> sample3 = new ArrayList<>(Arrays.asList("a", "b", "c")); // インスタンス化時に値を設定
```
<br>

**メソッド**
```java
arrays.add("sample"); // 末尾に追加
arrays.add(1, "sample"); // 位置指定追加（第1引数は配列インデックス番号）
arrays.set(0, "sample"); // 値の上書き（第1引数は配列インデックス番号）
arrays.get(0); // 要素取得（引数は配列インデックス番号）
arrays.size(); // 要素数
arrays.isEmpty(); // 要素数が0であるか判定
arrays.contains("abc"); // 引数の値が含まれているか判定
arrays.indexOf(); // 指定要素が何番目にあるか検索
arrays.clear(); // 要素を全て削除
arrays.remove(0); // 要素を削除（引数は配列インデックス番号）（ 後続の要素は1つ繰り上がる, 複数ある場合は先頭のみ ）

// 考察中
arrays.addAll(他リスト名); // 値を全て追加
arrays.addAll(Arrays.asList(5, 6, 7)); // 値を全て追加（他Listに依存せず直接追加する値を入力）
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