# 設定

```js
const quillToolbarOptions = [
    // 太字、斜体、下線、？strike
    ['bold', 'italic', 'underline', 'strike'],
    //
    ['blockquote', 'code-block'],
    // リンク、画像、動画、数式
    ['link', 'image', 'video', 'formula'],

    // 見出し h1, h2 …
    [{ 'header': 1 }, { 'header': 2 }],
    //
    [{ 'list': 'ordered' }, { 'list': 'bullet' }],  
    [{ 'script': 'sub' }, { 'script': 'super' }],
    [{ 'indent': '-1' }, { 'indent': '+1' }],
    [{ 'direction': 'rtl' }],

    //
    [{ 'size': ['small', false, 'large', 'huge'] }],

    // 文字色、背景色
    [{ 'color': [] }, { 'background': [] }],
    [{ 'font': [] }],
    [{ 'align': [] }],
];
```

<br>
