# 概要
汎用的なワークフローエンジン<br>

**■料金**<br>
パブリックリポジトリの場合は無料。<br>
プライベートリポジトリの場合は従量課金。（月ごとに無料枠有り）<br>
コストを抑えたい場合は「Ubuntu」を使用しましょう。<br>

CIは多くの場合、プルリクエストの作成時と更新時に実行します。（書籍より）<br>
CIは多くの場合、自動テストと静的解析を組み込みます。（書籍より）<br>

静的解析おすすめは「actionlint」（書籍より）<br>

GitHub Actions チートシート<br>
https://qiita.com/Hurry_Fox/items/c6e63c26621a63c3a11d<br>

<br>

# Secrets
API キーやパスワードなどの機密情報を安全に管理するための機能です。<br>
登録した値は暗号化されます。<br>
ワークフローで変数として使用できる。<br>

上部の[Settings] > [Secrets and variables] > [Actions]<br>

**■ New repository secret（新規登録）**<br>

**■ ワークフローで使用する**<br>
```yaml
  API_KEY: ${{ secrets.SAMPLE_API_KEY }} # ${{ シークレットキーを参照 }}
```

<br>

# ワークフローファイル
yaml形式のワークファイルをリポジトリへ追加するだけで実行可能。

配置 `.github/workflows` ※ここ以外へ配置しても動作しません。<br>

`name` は適切に設定しましょう。GitHubで閲覧する際に便利です。<br>

```yaml
# ワークフロー名
name: sample

# イベント
on: push

# デフォルトシェル
# シェルを使用する場合は全てのワークフローに機械的に導入するのをおすすめ（書籍より）
defaults:
  run:
    shell: bash

# ジョブ（複数ジョブ可能）
jobs:
  # 1つ目のジョブ
  hello:
    name: Sample Job
    # ランナー（ジョブの実行環境 ubuntu、windows、macの3種類から選択）
    # ubuntu-latest: Unitテストの実行、EC2へデプロイ等 ※基本的に「ubuntu-latest」で問題ない
    runs-on: ubuntu-latest

    # タイムアウト（すべてのワークフローに必ず設定すること ※デフォルトが360分のため）
    timeout-minutes: 1

    steps:
      # 2023頃 v4 導入
      - uses: actions/checkout@v4

      - name: Sample step
        run: echo "Hello, world"
```

<br>

## on<br>
起動イベントを指定する。<br>
複数イベントの指定も可能。<br>

```yaml
# git push
on: push

# push はフィルターを使用して細かく制御することができる
on: push
  branches:
    - main

# プルリクエスト
on:
  pull_request:
    # アクティビティタイプ
    types:
      - opened
```

<br>

## steps<br>
stepsは複数指定可能。<br>
シェルコマンドの実行とアクションの呼び出しが可能。<br>

```yaml
steps:
  - name: Sample Step

  # アクション「checkout」: リポジトリからソースの連携が可能になります
  - uses: actions/checkout@v4
  - run: echo "Hello, world"
```

<br>

## 環境変数
```yaml
jobs:
  run:
    # 環境変数定義
    env:
      SAMPLE_MESSAGE: hello # 環境変数設定
    steps:
      - run: echo "${SAMPLE_MESSAGE}" # 環境変数参照
```

<br>

# Actions（アクション）
**■GitHub Marketplace**<br>
アクションを探すことができる。<br>
https://github.com/marketplace<br>

<br>

# （応用）PHPUnit Laravel

参考になりそうなサイト: https://www.oookey.co.jp/blog/020_programming.html<br>

```yaml
jobs:
  test:
    name: Sample Job
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: '8.3'
          extensions: oci8, pdo_oci, mbstring

      # 【Laravel】Composerのインストール
      - name: Install Composer
        run: composer install --no-interaction --prefer-dist

      # 【Laravel】envのコピー
      - name: Copy env
        run: cp .env.example .env

      # 【Laravel】キーの作成
      - name: Generate key
        run: php artisan key:generate
```

CIでは「そのスイートにあるテストは全部回す」が普通です。※GPT5.1<br>
<br>
