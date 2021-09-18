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

## throws
例外エラーをメソッド呼び出し元へ渡す<br>
例外クラスは`Exception`より詳細にすること（IOExceptionなど）<br>
```java
public void sampleMethod() throws Exception {
  // 例外エラーが発生すると呼び出し元へ渡す
}
```
<br>

## 例外処理すべき処理
x