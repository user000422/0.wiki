# プログラミング
```php
// Controller

public function index()
{
    // 例）ユーザ情報取得
    $users = User::all();

    // 基本型 JSON response
    return response()->json([
        'status' => true,
        'users' => $users,
    ], 200);
}
```

<br>