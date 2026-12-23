
`now()` は Carbonを呼び出している。<br>

```php
// 現在日時を取得: YYYY-MM-DD HH:MM:SS
$currentDateTime = now();

// 現在日付を取得: YYYY-MM-DD
$today = today();

// 一週間前
$result = $currentDateTime->subWeek();
```

<br>

Laravelで日付操作をする場合は、Carbonではなく「CarbonImmutable」を使用する<br>
https://qiita.com/kbys-fumi/items/b923cdfb09c8f5c35fce<br>

<br>
