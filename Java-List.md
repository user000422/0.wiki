<b>ArrayList</b> `List< 型 > リスト名 = new ArrayList< 型 >();`<br>
String型を使いたい場合は `List<String> リスト名 = new ArrayList<String>();`<br>
int型を使いたい場合は `List<Integer> リスト名 = new ArrayList<Integer>();`<br>
<br>

<b>要素の操作</b>
```java
リスト名.add("水"); // 文字列の追加

リスト名.set(0, "氷"); // 文字列の上書き（ 0番目の要素を"氷"に上書き ）

System.out.println(リスト名.get(2)); // 指定番数に格納されている要素を取得
```