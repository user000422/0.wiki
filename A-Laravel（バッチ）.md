# 管理
`app/Console/Kernel.php` が全てを管理。<br>

<br>

# 起動間隔

```php
everyMinute : 毎分
everyFiveMinutes : 5分
dailyAt('2:00') : 毎日2:00
```
<br>

# 手動実行
`protected $signature` の値に依存。<br>

```shell
php artisan batch:sample-batch
```

<br>


