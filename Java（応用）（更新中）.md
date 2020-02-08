**乱数（ java.util.Random ）**<br>
Math.random は少数値を発生させるため不便<br>
```java
Random r = new Random(); // 必須 Random インスタンス生成

int i = i.nextInt(10); // 0~10 の整数で乱数生成
boolean b = r.nextBoolean();  // 真偽値（true or false）を乱数生成
```
<br>