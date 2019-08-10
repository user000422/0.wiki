<b>ActionSupport</b> … test
```java
// 基本構文
public class アクションクラス名 extends ActionSupport implements SessionAware {

	public String execute() {
		// 処理内容
	}

	// getter & setter
}
```
<br>

<b>if</b>
```java
if(session.containsKey("キー")) // session に 指定キー が存在してたら

if(○○○.length() < 6) // 文字数 が 6 より小さい場合

if(○○○.equals("")) // 何も入っていない場合

if(○○○.equals(dto.getName())){ ･･･ } // ○○○ と dto に格納されている name が 同じ場合 

// どちらが正しいか調査する必要あり
// session の hungry の 値 を int型 に 変換しその値 が 1 より大きい場合
if((Integer)(session.get("hungry")) >= 1){ ･･･ }
if((Integer)session.get("hungry") >= 1){ ･･･ }

// userInfoDTO に 格納されている loginId を 呼び出しその値 が null の 場合
if(userInfoDTO.getLoginId() == null) { ･･･ }
```
<br>

<b>変換</b>
```java
// map の 値を int へ 変換 +1 して上書き (演算 if == 1 等で動作確認済み)
int intHungry = Integer.parseInt(session.get("hungry").toString());
session.put("hungry", intHungry +1);

// session(map) の 値を int へ 変換 (internous式)
int ○○○ = Integer.parseInt(String.valueOf(session.get("キー")));

// session内 Object型の値を String型へ変換
String ○○○ = session.get("キー").toString();

// session内 Object型の値を String型へ変換
String.valueOf(session.get("○○○"))

// session内 Object型の値を int型へ変換
(int)session.get("○○○")
```
<br>

未検証（session削除）<br>
```java
session.remove("○○○");
```
<br>