```

■ 製品紹介サイト: CloudFront + S3

■ 取引データを API Gateway RESTAPI 送信 → S3 格納 → Athena 分析

■ S3トリガー 格納検知 → Lambda起動

■ マイクロサービス: API Gateway → Lambda → DynamoDB or RDS

■ ダウンロード/アップロード するWebフォーム: S3署名付きURLで対応可

■ EC2可用性: ALB 配下に Auto Scaling を設置

■ PDF → S3 格納 → S3イベント 検知 通知 → Lambda サービス呼び出し → Textract OCR（テキスト化）

■ Webアプリ LBセッション問題
ElastiCache にセッションを保存することで、どのサーバに振り分けれられても、ログイン情報維持可能。

■ Webアプリ LBファイル同期問題
EFS にファイルを保存することで、どのサーバに振り分けれられても最新の共通ファイルを参照可能。

```