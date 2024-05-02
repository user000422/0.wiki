# VPC（Virtual Private Cloud）
AWSにプライベートなネットワーク環境を構築<br>
リージョンを選択して作成<br>
インターネットゲートウェイ … インスタンスとインターネットの通信を可能にする<br>

**トラフィック制御（ファイアウォール）**
| | セキュリティグループ | ネットワークACL |
| ---- | ---- | ---- |
| 対象 | VPC内のリソース | サブネット |
| 形式イメージ | ホワイトリスト | ブラックリスト |

<br>

# ELB（Elastic Load Balancing）
EC2を同じ構成で複数のアベイラビリティゾーンに配置できる<br>
インスタンス間のトラフィックを分散する<br>
ロードバランサーの選び方 … http/httpsは「Application Load Balancer」、それ以外は「Network Load Balancer」<br>

<br>