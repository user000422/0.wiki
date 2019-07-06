<b>ArrayList</b> `List< 型 > リスト名 = new ArrayList< 型 >();`<br>
String型を使いたい場合は `List<String> リスト名 = new ArrayList<String>();`<br>
int型を使いたい場合は `List<Integer> リスト名 = new ArrayList<Integer>();`<br>
<br>

<b>要素の操作</b>
```java
リスト名.add("水"); // 文字列の追加

リスト名.set(0, "氷"); // 文字列の上書き（ 0番目の要素を"氷"に上書き ）

System.out.println(リスト名.get(2)); // 要素を取得（ 2番目の要素を指定 ）

リスト名.remove(1); // 要素を削除（ 裏の追加処理で2番目の要素が1番目に移動 ）
```
<br>

<b>for</b>
```java
```