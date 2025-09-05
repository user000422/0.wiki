# 管理

| Laravel ver | 管理ファイル |
| --- | --- |
| 10 | `app/Console/Kernel.php` |
| 11 | `routes/console.php` |

<br>

# 起動間隔
| 名称 | 間隔 |
| --- | --- |
| daily | 毎日 00:00 |
| everyMinute | 毎分 |
| everyFiveMinutes | 5分 |
| dailyAt('2:00')  | 毎日 2:00 |

<br>

# スケジュール実行するにはcronの設定が必要
毎分cronを走らせるのが一般的。
```shell
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

<br>

# コマンド
```shell
# バッチファイル作成
php artisan make:command SampleBatch
```

**■オプション（引数）を利用する方法**<br>
参考: https://qiita.com/shosho/items/af15ef1d94a0a7f34e8e<br>

<br>

# 手動実行
`protected $signature` の値に依存。<br>

```shell
php artisan app:sample-batch
```

<br>

# スケジュール定義（routes/console.php）
https://readouble.com/laravel/11.x/ja/scheduling.html

```php
use Illuminate\Support\Facades\Schedule;

Artisan::command('inspire', function () {
    $this->comment(Inspiring::quote());
})->purpose('Display an inspiring quote');

Schedule::command('app:sample-batch')->daily();
```

<br>

# コーディング
```php
// app/Console/Commands/[サンプル].php

// 引数パターン
protected $signature = 'app:sample-batch {user_id?}';
```

<br>
