<b>構文</b><br>
右側ダイアモンド内の型は省略可（ここでは省略で進めている）
```java
List<String> リスト名 = new ArrayList<>(); // String型を使いたい場合
List<Integer> リスト名 = new ArrayList<>(); // int型を使いたい場合
List<String> リスト名 = new ArrayList<>(Arrays.asList("a", "b", "c")); // インスタンス化時に値を設定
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