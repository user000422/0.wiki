# 基本情報
`PHP 7.1`以降必須。<br>
2005年に登場。<br>
MVCアーキテクチャに基づいて設計されている。<br>
非常に堅牢であり大規模開発の実績も多く、Webアプリケーション開発に必要な機能は全て備えている。<br>
`CakePHP` `Laravel`と比較し`Symfony`は古いフレームワークである。<br>
`CakePHP` `Laravel`も`Symfony`を基に作られている。<br>
`Mojavi`の影響を強く受けている<br>

Symfonyバージョンについて（公式） https://symfony.com/releases
| バージョン | サポート終了 | PHP条件 | 長期サポート版 |
| --- | --- | --- | --- |
| 4.4 | 2023/11 | 7.1 以上 | ○ |
| 5.4 | 2025/11 | 7.2 以上 | ○ |
| 6.3 | 2024/01 | 8.1 以上 |   |

<br>

# 導入
**■Composer**<br>
公式サイト : https://getcomposer.org/download<br>
公式サイトの `Command-line installation` を参考にしながらインストール<br>
ダウンロードした`composer.phar`を`/usr/local/bin/composer`に移動する。<br>
権限を変更する。`chmod a+x /usr/local/bin/composer`<br>

<br>

# Controller
**■命名**<br>
`SampleController.php` が一般的。<br>

**■基本型**<br>
アノテーションによるルート … `@Route([URLでアクセスするパス部分], name=[割り当てる名称])`<br>
AbstractControllerの継承 … 継承するのが一般的、便利な機能を備えている。<br>
```php
namespace App/Controller;

use XXXXX/Controller/AbstractController;

class SampleController extends AbstractController
{
    /**
     * @Route("/sample", name="sample")
     */
    public function index()
    {
        return new Response('Hello');
    }
}
```

<br>

# ルーティング
ルート … アドレスと処理との関連付け<br>
アノテーションによるルーティングと、ルート設定ファイルによるルーティングの2種類ある。<br>
アノテーションによるルートはコメントを複数行にしなければエラー<br>
ルート設定ファイル `config/routes.yaml`<br>
```shell
# path : パスの指定（URLのドメインより後ろのパス）
# controller: コントローラーとアクションの指定
sample:
  path: /sample
  controller: App/Controller/SampleController::index
```

<br>

# テンプレートエンジン（Twig）
Symfony標準のテンプレートエンジン。非常に分かりやすいシンプルな構文。
**レンダリング** … 表示する画面の特定の箇所に動的に値を設定する。<br>

<br>

# クラス
標準でSymfonyに用意されているクラス。<br>

| クラス名 | 説明 |
| --- | --- |
| JsonResponse | JSONとデータ連携 |


