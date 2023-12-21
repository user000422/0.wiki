# 概要
AWS SAM（Serverless Application Model）<br>
サーバレスアプリケーション構築用フレームワーク。<br>
Lambda等の構築を簡易にする。<br>
CloudFormationの拡張機能。<br>
2019年には話題になっている。<br>
参考サイト : https://zenn.dev/ttani/articles/aws-sam-setup<br>

<br>

# AWS SAM テンプレート（template.yaml）
アプリケーション（Lambda等）を定義。<br>
JSON/YAMLで記述。<br>
CloudFormationテンプレートの拡張機能。 「CloudFormation」と密接な関係にある。<br>
CloudFormation構文、SAM構文のどちらも使用可能。<br>
Lambda定義<br>
```yaml
# sample
```

<br>

# AWS SAM CLI
テンプレートを用いて構築するツール。<br>
SAM関連のコマンドを扱う。<br>
SAMテンプレートで定義されたリソースのデプロイ。<br>

<br>

# Lambda
`プロジェクトディレクトリ`配下に<br>


