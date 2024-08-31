# PHP Unit
最初から導入済み。<br>

`projext/phpunit.xml` … PHPUnit設定ファイル。<br>
`projext/tests/Feature` … PHPUnit実行フォルダ。<br>

<br>

**■実行**<br>
```shell
# ファイル個別に実行
./vendor/bin/phpunit tests/Unit/SampleTest.php

php artisan test
# or
vendor/bin/phpunit
```

<br>

**■テストクラス作成**<br>
テストケースのクラス名は末尾が「Test」であること。<br>

```shell
# テストクラスの作成（Feature配下）
php artisan make:test SampleTest

# テストクラスの作成（Unit配下）
php artisan make:test SampleTest --unit
```

<br>

**■テストクラス**<br>
ここではアノテーションに「@test」の設定前提で進める。<br>
```php
/*
 * @test
 */
public funtion example() {
    //
}
```

<br>