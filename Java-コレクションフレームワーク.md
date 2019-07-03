<b>コレクション</b> ･･･ 複数の要素の集まり<br>
<b>コレクションフレームワーク</b> ･･･ コレクションを扱う機能<br>

<h2>List（ java.util.List ）</h2>

複数の要素の順番を保持する（ 配列の代わりとしても使用 ）<br>
配列と違い後から要素数（ 個数 ）を変更することが可能<br>

| クラス | 任意の要素へのアクセス | 要素の途中追加、削除 |
----|----|----
| ArrayList | 高速 | 低速 |
| LinkedList | 低速 | 高速 |

<b>定義（インスタンス化方法）</b><br>
　`List< 要素の型 > 変数名 = new ArrayList< 要素の型 >();`<br>
　`List< 要素の型 > 変数名 = new LinkedList< 要素の型 >();`<br>
<br>
<b>addメソッドで値の記憶</b><br>
　`変数名.add("1");`<br>
<b>getで要素の取得</b><br>
　例）`System.out.println(変数名.get(i));`<br>
　`get(0)` ･･･ 格納されている箇所を指定して取り出せる<br>
```java
public void static main(String[] args){
　List<String> list = new ArrayList<String>();
　list.add("1"); // List [0]番に 1 を格納
　list.add("2"); // List [1]番に 2 を格納
　for( int i = 0, i < list.size(); i++){
　　System.out.println(list.get(i));
　}
}
// 実行結果　縦に1,2
```
<b>for 拡張文（List の終わりまでループ）</b><br>
`for( Listの型 変数名 : ループ処理させたいList変数名 ){ ･･･ }`<br>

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