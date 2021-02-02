**ファイル自体の文字エンコードは「改行=LF」にしておくこと**<br>

**Shebang（#!/bin/sh）** … ※ソース最上部に記述する
```sh
#!/bin/sh
echo Hello
```
<br>

**変数**<br>
変数名には、英数字と「_」のみ使用可能<br>
```sh
sample=apple #変数作成 右辺が変数の値
echo ${sample} #変数参照 ※参照する変数は{}で囲うこと
```
<br>

**配列**<br>
```sh
array=("red" "blue" "green") … #配列作成（初期値を指定し作成）
```
<br>