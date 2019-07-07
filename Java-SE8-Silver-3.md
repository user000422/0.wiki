<b>【9章-1】Stringオブジェクト 作成制約</b><br>
new を使ってインスタンス化 … `String a = new String("abc");`<br>
ダブルクオーテーションで括った文字列リテラルを記述 `String b = "abc";`<br>

<b>★【9章-2】Stringオブジェクト は 不変（immutable）オブジェクト</b><br>
Stringオブジェクトのインスタンス化後は文字列や値の変更不可<br>
文字列の変更には新しいインスタンス化が必要<br>
`replaceALL`メソッドを使うと文字列の置換が可能<br>

<b>【9章-3 & 4 & 5 & 6 & 7 & 8 & 9 & 10 & 11】Stringクラスのメソッド</b><br>
`charAt`メソッド … 文字列から引数で指定した位置にある1文字だけを抜き出す（※文字番号は0から始まる）<br>
`indexOf`メソッド … 引数で指定された文字が文字列のどの位置に存在するか調べる（※文字番号は0から始まる）（存在しなければ0）<br>
`substring`メソッド … 文字列から任意の文字列を抽出（※文字番号は0から始まる）（文字と文字の間に線を引かないと理解不能）<br>
　`abc` = `0|a|1|b|2|c|3` … (1,3)と指定された場合 答え`bc`<br>
`trim`メソッド … 文字列の前後の空白のみ除去（タブや改行も）（エスケープシーケンス「¥t」等も除去）<br>
`replace`メソッド … 文字列を置き換える（順番に全て置換）<br>
　`String test = "aaaa";` `test.replace("aa", "b")` … `"bb"`<br>
`length`メソッド … 文字数を戻す（`ABCde`は 5）<br>
`startsWith`メソッド … 文字列が引数で指定された文字で始まるか調べ真偽値を返す<br>
`endWith`メソッド … 文字列が引数で指定された文字で終わっているか調べ真偽値を返す<br>
　`String a = abc;` `System.out.println(a.startsWith("a"));` `true`<br>
`split`メソッド … 正規表現で指定した文字列の箇所を分割する（正規表現と一致する箇所がない場合分割処理せずにそのまま表示）<br>
　正規表現の定義済み文字クラス 少しだけ紹介（`¥s`…空白文字, `¥w`…単語構成）記述時は「¥」をさらに1つ追加しエスケープ`¥¥s`<br>
`concat`メソッド … オブジェクト内部の文字列と引数に指定された文字列を連結<br>
　`String a = "Hello, ".concat("Java!");` 出力すると…`Hello, Java!`<br>

<b>【9章-12 & 13】演算子と文字列の連結制約</b><br>
数値の加算と文字列の連結は左から実行<br>
　`String a = 10 + 20 + "a";` … `30a`<br>
　`String a = "a" + 10 + 20;` … `a1020`<br>
参照を持たない意味の`null`も文字列に置き換えて計算される<br>
　`String a = null;` `a += "null";` … `nullnull`<br>

<b>【9章-14】StringBuilderクラスの基本</b><br>
文字列 + 余分のバッファ（容量16文字分）を持つクラス<br>
`StringBuilder a = new StringBuilder("abc");` `System.out.println(a.capacity());` … `19`<br>
文字3つ（容量3）+ StringBuilder(容量16) = 19<br>

<b>【9章-15 & 16 & 17 & 18 & 19 & 20】StringBuilderクラスのメソッド</b><br>
<b>appendメソッド</b><br>
文字列に新しい文字列を追加するメソッド（既存の文字列の後ろに追加されていく）<br>
プリミティブ型はすべて受け取ることが可能（数値も真偽値も全て文字に変換されて受け取る）<br>
<br>
<b>insertメソッド</b><br>
文字列を任意の場所へ挿入するメソッド（第1引数…挿入場所（文字と文字の間に線引くタイプの）, 第2引数…挿入する文字列）<br>
`"abcde"` `変数.insert(2, "g");` … `"abgcde"`<br>
<br>
<b>deleteメソッド</b><br>
引数に指定した範囲（文字と文字の間に線引くタイプの）の文字列を削除<br>
`"abcde"` `変数.delete(1, 2);` … `"acde"`<br>
<br>
<b>deleteCharAtメソッド</b><br>
引数で指定した位置にある文字を削除（文字番号は0から始まる）<br>
`"abcde"` `変数.deleteCharAt(2);` … `"abde"`<br>
<br>
<b>reverseメソッド</b><br>
文字列を反転<br>
`"abcde"` `変数.reverse();` … `"edcba"`<br>
<br>
<b>subSequenceメソッド</b><br>
subStringメソッドと同じ動き（文字列の抽出）<br>
`"abcde"` `CharSequence 変数 = ○○.subSequence(1, 5);` … `"bcde"`<br>
<br>

<h2>ラムダ式</h2>

<b>【9章-21】ラムダ式 宣言</b><br>
処理ブロックで変数を使う場合は引数で宣言する必要がある<br>
引数の宣言時にはデータ型を省略することができる<br>
`Algorithm logic = (String name) -> {System.out.println(name); };`<br>
`Algorithm logic = (name) -> {System.out.println(name); };`<br>

<b>【9章-22】ラムダ式 基本構文の省略について</b><br>
基本構文 `関数型インターフェースの型 変数名 = ( 引数 ) -> { 処理 };`<br>
「()」は省略可 … `関数型インターフェースの型 変数名 = 引数 -> { 処理 };` （※引数が2つ以上の場合は省略不可）<br>
「{}」は省略可 … `関数型インターフェースの型 変数名 = ( 引数 ) -> 処理 ;` （※実行したい処理が2つ以上の場合は省略不可）<br>
※「{}」を記述する場合はreturn必須, 「{}」を省略する場合はreturnの記述禁止<br>

<b>【9章-23】ラムダ式 変数スコープ</b><br>
メソッド内で宣言したローカル変数と同じ名前の変数をラムダ式の引数名として使うことはできない<br>
コンパイルエラー<br>

<b>【9章-24】ラムダ式 アクセス範囲（難解）</b><br>
ラムダ式外のローカル変数へアクセスは可能<br>
しかし値の書き換えをするとコンパイルエラー（実質的にfinalな変数は可）<br>

<b>【9章-25】ラムダ式 関数型インターフェース（難解放棄）</b><br>
`Predicate` … ジェネリックスで宣言した型の引数を受け取り、boolean型を戻す関数型インターフェース<br>
<br>

<h2>API</h2>

<b>【9章-26】API java.time.LocalDate</b><br>
不変オブジェクト（immutable）… 値が変更されたか気にしなくていいメリット<br>
スレッドセーフ … 月の設定で実際の値をそのまま使える<br>
`ofメソッド` … 日付を指定<br>
`nowメソッド` … 現在の日付<br>
`parseメソッド` … 文字列の日付をLocalDateクラスへ変換<br>

<b>【9章-27】API java.time.LocalTime</b><br>
不変オブジェクト（immutable）… 値が変更されたか気にしなくていいメリット<br>
ofメソッド, nowメソッド, parseメソッドを使える<br>
plusHoursメソッド … 時間追加（不変オブジェクトの時間は変更できない）<br>

<b>【9章-28】API java.time.Duration</b><br>
時刻の差を扱う<br>
betweenメソッド … 2つの日時差を計算し戻す<br>
　`Duration d = Duration.between(変数A, 変数B);`<br>
toHoursメソッド … Durationで計算したものから時間差を取り出す<br>
　`System.out.println(d.toHours());`<br>

<b>【9章-29】API java.time.Period</b><br>
日付の差を扱う<br>
betweenメソッド, untilメソッドを使える<br>
`Duration x = now.until(target);` … nowとtargetの日付差を取り出す<br>

<b>【9章-30】API java.time.format.DateTimeFormatter</b><br>
フォーマット設定<br>
formatメソッド … 文字列変換設定<br>
`String a = time.format(DateTimeFormatter.○○○);`<br>

| フォーマッター | 例|
----|----
| BASIC_ISO_DATE | 20200101 |
| ISO_ZONED_DATE_TIME | 2020-01-01T00:00:00+09:00[Asia/Tokyo] |
| ISO_INSTANT | 2020-01-01T15:00:00Z |
| ISO_DATE_TIME | 2020-01-01T00:00:00 |
<br>

<h2>コレクションフレームワーク</h2>


<b>【9章-31 & 32 & 33 & 34 & 35 & 36 & 37】ArrayList</b><br>
オブジェクトであればどのような型でも使える<br>
必要に応じて要素数を自動的に増やす<br>
追加した順に並ぶ<br>
nullも値として追加できる<br>
重複した値も追加できる<br>
スレッドセーフではない<br>

変数宣言時に型変数をしなかった場合全てのObject型を使える<br>
`ArrayList list = new ArrayList<>();`<br>

<b>addメソッド … 値を追加</b><br>
`list.add(2, "B");` … 2番に"B"を追加する（場所の指定）（線を引いて番号をふる指定方法）<br>
そんざいしない箇所に追加（add）すると例外がスローされる<br>

<b>setメソッド … 値を置き換え</b><br>
`list.set(2, "B");` … 2番を"B"に置き換える（場所の指定）（0から番号ふる）<br>

<b>removeメソッド … 要素を削除（難解）</b><br>
`list.remove(2);` … 2番を削除（場所の指定）（0から番号ふる）<br>
削除対象が複数ある場合インデックスの若い方から削除される<br>
for文混じりの処理はカーソルが動く前に削除された要素の次の要素が1つ繰り上がる、その後カーソルが動く<br>
`for(String s : list) { if("B".equals(s)) { list.remove(s); }…` … "B"の次の要素は表示されない（難解）<br>

ArrayListはスレッドセーフではない<br>
並行処理中に片側がfor中にremoveすると例外がスローされる<br>