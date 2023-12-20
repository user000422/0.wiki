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

# AWS SAM（Serverless Application Model）
サーバレスアプリケーション構築用フレームワーク。<br>
Lambda等の構築を簡易にする。<br>
CloudFormationの拡張機能。<br>
2019年には話題になっている。<br>
参考サイト : xhttps://zenn.dev/ttani/articles/aws-sam-setup<br>

**■AWS SAM テンプレート**<br>
アプリケーション（Lambda等）を定義。<br>
JSON/YAMLで記述。<br>
CloudFormationテンプレートの拡張機能。
「CloudFormation」と密接な関係にある。<br>
CloudFormation構文、SAM構文のどちらも使用可能。<br>


**■AWS SAM CLI**<br>
テンプレートを用いて構築するツール。<br>
SAM関連のコマンドを扱う。<br>
SAMテンプレートで定義されたリソースのデプロイ。
```shell
# プロジェクトの作成
sam init
```

<br>

