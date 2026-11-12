## 基本概要
「JOIN」はできない。<br>
大容量のデータ保持には向いていない（コストが割高）。<br>
柔軟な検索は行えない。<br>

**■ストレージ**<br>
容量無制限、自動拡張。<br>
<br>

## 料金
https://aws.amazon.com/jp/dynamodb/pricing/on-demand/<br>
| 項目 | 金額 |
| --- | --- |
| ストレージ | 1GB単位 |
<br>

## Table class
| 項目 | Standard | Standard IA（低頻度用）|
| --- | --- | --- |
| コスト（ストレージ）| 高 | 安 |
| コスト（読/書）| 安 | 高 |
| | | |

<br>

**■テーブル**<br>
`パーティションキー` + `属性（値）` で構成される。<br>
RDBMSに例えると 主キーがパーティションキー、各カラムが属性。<br>
AttributeType … データ型<br>

| AttributeType | 型 |
| --- | --- |
| S | 文字列 |
| N | 数値 |

**■設計**<br>
テーブルは分けずに1つで。（テーブル1つがベストプラクティス）<br>
インデックスを利用することでパフォーマンスを向上できるが高コスト。<br>

<br>

# 操作
```shell
# 表示 テーブル一覧
aws dynamodb list-tables

# 表示 テーブル詳細
aws dynamodb describe-table --table-name sample_table
```

```shell
# テーブル作成
# ※カンマの後ろにスペース禁止
# ※キーを設定する属性以外はテーブル作成後に追加すること
aws dynamodb create-table \
--table-name sample_table \ # テーブル名を定義
--attribute-definitions \ # 属性を定義
  AttributeName=sample_id,AttributeType=N \
  AttributeName=sample_code,AttributeType=S \
--key-schema \ # スキーマを定義
  AttributeName=sample_id,KeyType=HASH \ # HASH 主キー
  AttributeName=sample_code,KeyType=RANGE \ # RANGE ソートキー
--provisioned-throughput \ # スループットを定義（これか何かが必須）
  ReadCapacityUnits=5,WriteCapacityUnits=5 \
--table-class STANDARD
```

<br>
