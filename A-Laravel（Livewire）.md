# 概要
JavaScriptを実装せずに動的なコンポーネントを作成できるライブラリです。<br>
バックエンド（Livewire）で返却するのは実際はJsonとHTML。<br>

図付き解説。<br>
https://qiita.com/sgrs38/items/ee36ecc18fd0b7b3ba38<br>

**■メリット**<br>
Ajax処理をフロントに記述する必要がなくなる。<br>

**■デメリット**<br>
情報が少ない。<br>

<br>

# メモ
「Alpine.js」はキーマン。<br>
「Alpine.js」はLivewireと共に誕生した仮想DOMを利用しない軽量のjavascriptフレームワークです。<br>

Livewire を選択した理由（元React使いの方の記事）<br>
https://qiita.com/koichi_engineer/items/7e9f2e8968ba53861d2f<br>

<br>

# コマンド

```shell
# コンポーネント作成
php artisan make:livewire ShowPosts
# 作成されるファイル: app/Http/Livewire/ShowPosts.php
# 作成されるファイル: resources/views/livewire/showposts.blade.php

```

<br>

# コンポーネント
実際の処理を記載する。<br>
`app/Http/Livewire/Sample.php`
```php
public function sampleSum()
{
    return 1 + 1;
}
```
<br>

表示（blade）側のコンポーネント。<br>
`resources/views/livewire/sample.blade.php`
```html
<button wire:click="sampleSum">コンポーネント実行ボタン</button>
```
<br>

素のbladeに埋め込む
```html
<body>
    <livewire:sample>
    @livewireScripts
</body>
```

<br>
