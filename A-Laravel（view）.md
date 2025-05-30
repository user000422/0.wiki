# テンプレート（Blade テンプレートエンジン）
**Laravelのビュー基本** … `テンプレート` > `レンダリング` > `表示（クライアント）`<br>

**テンプレートファイルを作成** … ` resources/views/sample/sample_view.php `<br>
テンプレートは、コントロールフォルダを作成し、コントロールごとに分けるのが一般的<br>

**■view作成コマンド**
```shell
# 最後の部分にファイル名（パス）
# app.blade.php
php artisan make:view app
```

Bladeテンプレートファイル命名規約 … `sample.blade.php` （[名].blade.php）<br>
ファイル名はケバブケース（ベストプラクティスより）<br>
Bladeのインデントはなぜ「半角スペース4つ」なのか。おそらくphpファイルだから…。<br>

継承 … 共通で使用したいテンプレートを継承する機能<br>
セクション … テンプレートページ内の区画（要素）<br>
コンポーネント … さらに部品を独立させたもの ※Ver.7で記述方法が変わった。<br>

よく使われる名前<br>
`index.blade.php` `layout.blade.php` `create.blade.php` `edit.blade.php`<br>

```html
<html> <!-- Bladeテンプレート resources/views/sample/sample_view.blade.php -->
<body>

  <!-- 変数をテンプレートに埋め込む（二重かっこで変数名を囲む）-->
  <p>{{$sample}}</p>
  <input type="hidden" value="{{$sample}}">

  <!-- actionでコントローラーを実行 -->
  <form method="POST" action="/sample_post">
    {{ csrf_field() }} <!-- Laravelでは「CSRF対策」が必須のためformには「@csrf」の記述が必ず必要 -->
  </form>

<!-- if ディレクティブ 条件によって表示内容を制御 -->
@if ($sample_color === 'red')
  <p> Hello red </p>
@elseif ($sample_color === 'blue')
  <p> Hello blue </p>
@else
  <p> Hello other </p>
@endif

<!-- for ディレクティブ 繰り返し -->
@foreach ($sample_array as $item)
  <!-- loop 繰り返しディレクティブ用変数 -->
  <!-- loop->index ループ回数を「0」からカウントする -->
@if (9 > $loop->index)
  <p> {{$item}} </p>
@endif
@endforeach

<!-- isset 定義済みでNULLではないこと-->
@isset($users)
    <p>変数は存在します。</p>
@endisset

</body>
</html>
```
<br>

```html
<!-- ベースレイアウトの例 views/layouts/app.blade.php -->
<!-- 名称「app.blade.php」は、公式とmonicaで使用されているため確定にしてもよさそう -->
<html>
<head>
  <!-- @yield 指定セクションを埋め込む -->
  <title>@yield('sample_section_name')</title>

  <!-- css public/css ディレクトリを参照する -->
  <link rel="stylesheet" href="{{ asset('css/app.css') }}">
</head>
<body>
</body>
</html>
```

```php
// ベースレイアウトを継承するテンプレート これが個別になる

// @extends ベースレイアウトを継承する
@extends('layouts.sample')

// @section 第1引数:セクション名, 第2引数:設定値
@section('sample_section_name', 'sample_value')

// コンポーネント読み込み x-[コンポーネント名]
<x-sample_component />
```

```html
<!-- コンポーネント views/components/sample_component.blade.php -->
  <p>hello</p>
```
<br>

# 基本型（レイアウト共通化）
```html
<!-- ベースレイアウト（views/layouts/app.blade.php） -->
<!DOCTYPE html>
<html lang="ja">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>@yield('title')</title>

        @stack('css')
        @stack('scripts')
    </head>
    <body>
        @yield('content')
    </body>
</html>
```
```html
<!-- 個別のテンプレート -->

```

<br>

# Component
参考: https://qiita.com/silver40/items/91340763b21da916577e
```shell
# make:component 作成（ディレクトリ指定も可 ※ディレクトリ名は大文字で始めること）
# ※「app/View/Components」と「resources/views/components」配下に作成される
php artisan make:component SampleBlock
```
<br>

表示部分は `resources/views/components` 配下のファイルに記述する。
```html
<!-- @props デフォルト値を設定することも可能 予約語に埋め込む -->
@props([
    'message' => 'デフォルトメッセージ',
])

<p>sample.</p>
```
<br>

bladeに埋め込む。ディレクトリを指定して作成している場合は `x-sampledir.sample` のような記述にする。
```html
<x-sampleBlock />

<!-- コンポーネントにパラメータを渡すことも可能 -->
<x-sampleBlock
    message="ここに値"
/>
```

Componentクラス
```php
public function __construct()
{
    // viewに変数を渡す（bladeは {{ $user_id }}で受け取る ）
    $this->user_id = 100;
}
```

<br>

# 応用（テーブルパターン）
```html
<table>
<!-- th割愛 -->
  @if (isset($items) && !empty($items))
  @foreach ($items as $item)
  <tr>
    <td>{{ $item->name }}</td>
    <td>{{ $item->email }}</td>
  </tr>
  @endforeach
  @endif
</table>
```

<br>
