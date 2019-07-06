<b>ArrayList</b> `List< 型 > リスト名 = new ArrayList< 型 >();`<br>
<b>構文</b>
```java
List<String> リスト名 = new ArrayList<String>(); // String型を使いたい場合
List<Integer> リスト名 = new ArrayList<Integer>(); // int型を使いたい場合
List<String> リスト名 = new ArrayList<String>(Arrays.asList("a", "b", "c")); // インスタンス化時に値を設定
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

リスト名.get(2); // 要素を取得（ 2番目の要素を指定 ）

リスト名.size() // 要素数を取得

リスト名.contains("abc") // リストに値が含まれているか ※調査中

リスト名.remove(1); // 要素を削除（ 裏の追加処理で2番目の要素が1番目に移動 ）
```
<br>

<b>for</b>
```java
```