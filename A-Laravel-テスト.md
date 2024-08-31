# PHP Unit
最初から導入済み。<br>

`projext/phpunit.xml` … PHPUnit設定ファイル。<br>
`projext/tests/Feature` … PHPUnit実行フォルダ。<br>

<br>

**■実行**<br>
```shell
php artisan test
# or
vendor/bin/phpunit
```

<br>

**■テストクラス作成**<br>
テストケースのクラス名は末尾が「Test」であること。<br>

```shell
php artisan make:test SampleTest
```

<br>