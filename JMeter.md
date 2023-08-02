# 概要
JMeterは、オープンソースの負荷テストおよび性能測定ツールです。<br>
主にWebアプリケーションやサーバーへの負荷をシミュレートして、性能や耐久性を測定するために使用されます。<br>
JMeterをプロジェクトで初めて使用する際には、以下の基本的な概念と手順を理解すると良いでしょう。<br>

<br>

# 導入
**■公式サイト**<br>
https://jmeter.apache.org

**■Java11（Open JDK）**<br>
https://jdk.java.net/java-se-ri/11

<br>

# 基本情報
| 名称 | 説明 |
| --- | --- |
| Thread Group | xxx |
| Simple Controller | xxx |
| | |

<br>

# 操作
**起動**<br>
`apache-jmeter-5.6.2\bin\jmeter.bat`<br>

**■要素の名前変更**<br>
要素をクリック > 右側のパネルで名前を変更<br>

**■閉じる（メッセージダイアログ）**<br>
There are test items that have not been saved.<br>
Do you wish to save before exiting?<br>
「保存されていないテスト項目があります。終了する前に保存しますか？」<br>

**■同時スレッド**<br>
同時に実行するユーザ数を設定<br>
`スレッドグループ` > `Number of Threads(users)` > 任意のスレッド数<br>

**■Java ヒープ値変更**<br>
`apache-jmeter-5.6.2\bin\jmeter.bat` をテキストエディタで開く<br>
```bat
REM Xms:初期値, Xmx:最大値
set HEAP=-Xms1g -Xmx1g -XX:MaxMetaspaceSize=256m
```
<br>



