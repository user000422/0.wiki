■SSL証明書<br>
SSL証明書は「AWS SCM」を利用して無料で発行できます。<br>

**■EC2 ユーザーデータ**<br>
初回起動時にしかスクリプトは起動しない（再起動時に起動させる方法はある）<br>
`sudo`は使用しないこと。<br>
ログ `/var/log/cloud-init-output.log`<br>

**■EventBridgeでLambdaを定期実行**<br>
・まずはLambdaで処理を作成<br>
単純な設定のみ > `lambda_function`でコード編集<br>
アクセス権限で適切なロールを設定すること<br>

・EventBridgeターゲットの選択<br>
`すべてのAPI` > `AWS Lambda` > `Invoke`<br>

<br>

**■CloudFormationでロールを作成**<br>
作成したいロールのテンプレートを公式から取得する。（大抵専用の紹介ページがある）<br>
CloudFormation StackSetでテンプレートをアップロード。<br>
基本的にデフォルトのまま「次へ」で作成。<br>

**■インスタンスタイプ変更**<br>
インスタンスを停止。<br>

**■AWS CLI アップデート**<br>
前提 : windowsサーバ、PythonによるCLI管理<br>
バージョン確認（PowerShell） `aws --version`<br>
バージョンアップコ（PowerShell） `pip install --upgrade awscli`<br>

<br>

# S3
**■アクセス許可**<br>
`アクセス許可` > `バケットポリシー` > `編集` > 下記を張り付け ※Resourceは読み替えること<br>
```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::sample-s3/*"
            ]
        }
    ]
}
```



<br>

