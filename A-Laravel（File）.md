
****■ダウンロード****
```php
public function showFile(string $filePath)
{
    $filePath = storage_path($filePath);

    // 出力バッファをクリア
    while (ob_get_level() > 0) {
        ob_end_clean();
    }

    return response()->file($filePath);
}
```