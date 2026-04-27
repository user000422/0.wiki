# 概要
PHP8<br>

型は必ず指定すること。<br>

PHP8系で追加された新機能まとめ（8.0〜8.3）実務で使える機能を厳選<br>
https://qiita.com/zeeeeen/items/ac44862eff69e83eb446<br>

<br>

## 関数
```php
// 基本型
public function getSample(string $message): string
{
    //
}

// 関数の戻り値の型指定
public function getAge(): int
{
  return 18;
}

// 真偽値型 boolより厳格 ※PHP8.2
public function isSample(): true
{
  return true;
}
```
<br>

## 比較
```php
// 「===」で比較すること
if ($sample === $input) { return false; }
```

## Enums
```php
enum SampleStatus: string {
  case Active = 'active';
}
```

<br>
