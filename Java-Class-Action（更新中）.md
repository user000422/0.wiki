```java
// 基本型
public class ○○○Action extends ActionSupport implements SessionAware{ ･･･ }
```
<b>ActionSupport クラスについて</b><br>
インターフェースで宣言されているので`return`の際に<br>
ダブルクオーテーションを付けずに`SUCCESS`や`ERROR`や`LOGIN`を使うことができる<br>
他の文字種だとダブルクオーテーション必須<br>
<br>

```java
public class アクションクラス名 extends ActionSupport{

	Private String name; // JSP から受け取る値を宣言

	public String getName(){ // getter
		return name ;
	}
　	public void setName(String name){ // setter
　　		this.name = name ;
　	}
}
```
<br>

<b>if</b>
```java
// session に キー( login_user_id ) が存在してたら
if(session.containsKey("login_user_id")){ ･･･ }

// dto の hungry の 値が 9 より大きい場合
if(dto.getHungry() > 9){ ･･･ }

// name の 文字数 が 6 より小さい場合
if(name.length() < 6){ ･･･ }

// name に 何も入っていない場合
if(name.equals("")){ ･･･ }

// name と dto に格納されている name が 同じ場合 
if(name.equals(dto.getName())){ ･･･ }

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
int logined = Integer.parseInt(String.valueOf(session.get("logined")));

// session内 Object型の値を String型へ変換
String 変数名 = session.get("キー").toString();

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

<b>ログイン認証</b>

```java
// 上部省略
private LoginDAO dao = new LoginDAO(); // インスタンス化
private LoginDTO dto = new LoginDTO(); // インスタンス化

public String execute() throws SQLException{ // execute 定義
	String ret = ERROR ; // return 初期値設定
	dto = dao.select(id, password); // DAO の select メソッドのデータ使用

	if(id == dto.getId()){ // if id と dto に格納された id の値が同じ場合
		if(password.equals(dto.getPassword())){ // if password と dto に格納された password の値が同じ場合
			ret = SUCCESS ; // return 変数 ret を書き換える
		}
　		return ret ; // 最後に値を返す
	}
}
```