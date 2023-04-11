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

