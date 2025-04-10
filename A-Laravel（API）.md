# 設定
**■APIのURLプレフィックスを変更したい。**<br>
参考サイト: https://www.blog.danishi.net/2020/05/11/post-3608/<br>

<br>

# 注意点
Laravelの非同期通信はヘッダーに「csrfトークン」を含めないと「419」エラーとなる。<br>
Laravelの非同期通信はヘッダーに「'Content-type': 'application/json'」を含めないと値が渡らない。<br>

<br>

# ルーティング
`routes/api.php`
```php
```

<br>

# プログラミング
公式リクエスト: https://readouble.com/laravel/10.x/ja/requests.html<br>
204はレスポンスボディがないためJavascriptでうまく判定しないとボディなしエラーになる<br>
```php
// Controller

public function index()
{
    // 例）ユーザ情報取得
    $users = User::all();

    // 200返却 基本型 JSON response
    return response()->json([
        'status' => true,
        'users' => $users,
    ], 200);

    // 204返却（更新や削除の成功）
    return response()->noContent();

    // 201返却（登録の成功）※noContentのように独自メソッドは用意されていない
    return response()->json(null, 201);

    // 500システムエラー
    return response()->json([
        'code'    => '',
        'message' => '',
    ], 500);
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
