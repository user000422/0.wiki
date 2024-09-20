# 概要
基本的で汎用的な検索機能の虎の巻。<br>

<br>

# blade
```html
<!-- ページネーション -->
<!-- appends($search_conditions) : ページ移動後も入力値保持用 変数は検索条件入力値 -->
@if (isset($users) && !empty($users))
    {{ $users->appends($search_conditions)->links() }}
@endif
```
<br>