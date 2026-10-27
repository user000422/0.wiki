# 概要
サーバーレスでプログラムのコードを実行できるサービス。<br>
イベントをトリガーにしてコードを実行する。<br>

<br>

# API Gateway
AWSサービスと連携するAPIの作成や管理ができる機能。<br>
Lambdaと相性が良い。<br>
インターネットからHTTPリクエストを受信し、Lambda関数を実行することができる。<br>

<br>

# コーディング
ここでは基本的に「Python」前提で考える。<br>

```python
# デフォルト関数「lambda_handler」に記述でよい
def lambda_handler(event, context):
    pass
```

<br>

**■動作検証**<br>
`コード` → `Test`<br>

<br>

# 基本設定（一般設定）
`設定` → `一般設定`<br>

**タイムアウト設定**<br>
関数実行タイムアウト設定（デフォルトは「3秒」と短いため変更推奨）。<br>

<br>
