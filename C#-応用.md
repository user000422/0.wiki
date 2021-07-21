**Using Statement** … using句で定義したブロックを抜けると自動で`Dispose`が呼び出される<br>
例外で抜けた場合も`Dispose`が呼び出されるため安全（tru-catchが必要なくなる）
```c#
using (var data = new StreamReader(@"C:/sample.txt"))
{
  // このブロックを抜けると、自動でDispose
}
```
<br>