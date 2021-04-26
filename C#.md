**変数**
```c#
var sample = "hello"; // 型推論（値がfalseならbool判定など）
int number = 10;
string text = "hello";
```
<br>

**if**
```c#
if(sample == false) { /* */}

// IsNullOrEmpty nullもしくは空の場合true
if(String.IsNullOrEmpty(sample)) { /* */}
```
<br>

**List**<br>
`ArrayList`はどんな型でも格納可能
```c#
var list = new List<string>();
var arrayList = new ArrayList();

list.Count(); // 格納された要素数
```
<br>