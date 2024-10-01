# PHP Unit
最初から導入済み。<br>

| パス | 説明 |
| --- | --- |
| projext/phpunit.xml | PHPUnit設定ファイル。 |
| projext/tests/Feature | PHPUnit実行フォルダ。リクエスト単位のテスト。 |
| projext/tests/Unit | PHPUnit実行フォルダ。メソッド単位のテスト。 |

<br>

**■実行**<br>
```shell
# ファイル個別に実行
php artisan test tests/Feature/SampleTest.php

# すべて実行
php artisan test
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

# setup
```php
/**
 * setup
 */
protected function setUp(): void
{
    parent::setUp(); // これが必須
}
```

<br>

# テストクラス

**■テストクラス**<br>
ここではアノテーションに「@test」の設定前提で進める。<br>
アノテーションに「@test」を設定することでメソッド名の先頭に「test」を付ける必要がなくなる。<br>
```php
/*
 * @test
 */
public funtion example() {
    // 結果判定（真偽値）
    $this->assertTrue(true);

    // 結果判定（一致）
    $this->assertEquals($str1, $str2);
}
```

<br>

**■APIテスト**<br>
```php
/*
 * @test
 */
public funtion example() {
    // GET
    $response = $this->getJson('/api/users');

    // テスト HTTPステータスコード
    $response->assertStatus(200);
}
```

<br>

**■アクセストークンが必要な場合のテスト**
```php
/*
 * @test
 */
public funtion example() {
        $response = $this->postJson('/api/login', [
            'email' => 'sample@gmail.com',
            'password' => 'password',
        ]);
        $this->accessToken = $response->json('access_token');
}
```

<br>