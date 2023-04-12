# 基本情報
PHPテストを行うためのフレームワーク<br>
実行時エラーログは`php_errors.log`<br>
対象クラスのロジックに「exit」が存在する場合はテストを行えない。（「exit」されないパターンは可能）<br>

よく出てくる単語
| 単語 | 意味 |
| --- | --- |
| expected | 期待結果 |

<br>

# ディレクトリ構成
```
/プロジェクトフォルダ
  ├─ tests
  │  └ unit
  │    └ sampleTest.php
  └─ phpunit.xml
```
<br>

# phpunit.xml（設定ファイル）
```
```
<br>

# [対象クラス名]Test.php（テストケース）
※PHPUnit4実績のソース
```php
<?php
require_once('/sample/targetClass.php'); // 対象クラスのパス

// 対象クラス+Testのクラスを作成 「PHPUnit_Framework_TestCase」継承は固定
class targetClassTest extends PHPUnit_Framework_TestCase
{
  // HERE
}
```
<br>

## （応用）データプロバイダ
コメントのアノテーションは重要<br>
```php
<?php
require_once('/sample/targetClass.php');

class targetClassTest extends PHPUnit_Framework_TestCase
{
    // データプロバイダ定義
    public function sampleDataProvider(){
        //
    }

    /**
     * @dataProvider sampleDataProvider
     */
    public function testTargetMethod($x, $y, $expected){
        //
    }
}
```
<br>

<br>

# エラー対応
**■テスト実行時に「Warning: require_once…」**<br>
1.対象クラスの「require_once」で定数を使用している場合はその定数をインクルードするための「require_once」をテストケースの最初に記述する。


