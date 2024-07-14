# 基本情報
公式: https://readouble.com/laravel/11.x/ja/validation.html<br>
標準のvalidateメソッドを使う方法は応用が全く効かないので非推奨。<br>
全部フォームリクエストでいいじゃんと思うでしょ？GETに対応してない時点で論外なのよ。POSTは良いと思う。<br>
<br>

# 実践
Validatorファサード型。makeメソッドで自由な処理が可能。<br>
```php
// 参考書式
use Illuminate\Support\Facades\Validator;

public function store(Request $request)
{
    // バリデーションルールの定義
    $rules = [
        'name' => 'required',
        'age' => 'integer',
        'title' => 'required|unique:posts|max:255',
        'publish_at' => 'nullable|date',
    ];

    //　バリデータインスタンスでバリデーションを実施
    $validator = Validator::make($request->all(), $rules);

    // バリデーション失敗
    if ($validator->fails()) {
        // TODO
    }

    // バリデーション済みデータの取得
    $validated = $validator->validated();
}
```
