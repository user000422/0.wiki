# 基本情報
REST APIについて理解していることが前提。<br>
RESTfulな設計に基づいている。<br>

**■形式**<br>
「YAML」「JSON」の2形式に対応。<br>
「YAML」の方が読み書きしやすいのでおすすめです。<br>
「YAML」はコメントを記述できる。<br>

<br>

# with Laravel
```shell
# swagger-php 導入
composer require zircote/swagger-php

# OpenAPI yaml出力（下記の場合はLaravelプロジェクトのディレクトリでコマンド実行）
./vendor/bin/openapi app -o openapi.yaml
```

```php
use OpenApi\Attributes as OA;

#[OA\Info(title: "Sample API", version: "0.1")] // Info 必須
#[OA\Server(url: "http://localhost:8080")]
class SampleController extends Controller
{
  #[OA\Get(path: '/sample', tags: ['Sample'])] // HTTPメソッド 必須
  #[OA\Response(response: 200, description: 'OK')] // Response詳細 必須
  public function index()
  {
    //
  }
}
```
<br>
