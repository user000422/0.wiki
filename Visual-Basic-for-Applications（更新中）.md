**Visual Basic Editor起動** … `Alt` + `F11`<br>

**モジュール挿入** … `挿入` -> `標準モジュール`<br>
**モジュール削除（解放）** … `対象のモジュールを右クリック` -> `xxxの解放` -> `いいえ（エクスポート）`<br>
**モジュール名変更** … `対象のモジュールをダブルクリック` -> `左下プロパティウィンドウのオブジェクト名`<br>

**Enterキーで自動整形されることを意識しておく**<br>
**自動整形を利用することを前提とし、入力は全て小文字で行うこと**<br>
**プロシージャ作成** … `sub プロシージャ名` を入力し`Enter`（プロシージャ名は任意の名前で）<br>

**オブジェクト.プロパティ = 値**<br>

**コメントアウト** … シングルクォーテーションの後ろの文字列<br>

```vba
Sub Sample()

  Range("A1") = "いぬ" ' セルに文字入力
  Range("A1:B2") ' セル範囲指定
  Range("A:A") ' 列全体指定
  Range("A:C") ' 列全体複数指定

End Sub
```
<br>

**選択したセルに図形を挿入**<br>
```vba
Sub Function()
  Dim Sample As Range
  Set Sample = Selection
  With ActiveSheet.Shapes.AddShape(msoShapeRectangle, Sample.Left, Sample.Top, 50, 50)
  End With
End Sub
```
<br>