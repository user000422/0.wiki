## throw
任意のタイミングで例外エラーを発生させる<br>
例外エラー発生後はcatch句に<br>
```java
if(count == 0) {
  throw new Exception("0以外は例外だよ"); // 例外クラスをインスタンス（ここではException）
}

catch(Exception e) {
  // ここに
}
```
<br>

## 例外処理すべき処理
x