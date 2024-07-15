# ルーティング
`routes/api.php`
```php
```

<br>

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

# ダウンロード
```php
// Controller

// 参考書型
public function download()
{
    $response = Response::download('/path/file.pdf');

    // 基本型 JSON response
    $response = response()->download(
        '/path/file.pdf',
        'users.pdf',
        [
            'content-type' => 'application/pdf',
        ]
    );

    return $response;
}
```

<br>
