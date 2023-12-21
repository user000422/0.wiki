# 基本概要
`NoSQL` `フルマネージド` `高可用性` `容量無制限`<br>
「JOIN」はできない。<br>
大容量のデータ保持には向いていない（コストが割高）<br>


**■料金**<br>
https://aws.amazon.com/jp/dynamodb/pricing/on-demand/<br>
| 項目 | 金額 |
| --- | --- |
| ストレージ | 1GB単位 |
<br>

**■ストレージ**<br>
自動拡張<br>

**■テーブル**<br>
`パーティションキー` + `属性（値）` で構成される。<br>
RDBMSに例えると 主キーがパーティションキー、各カラムが属性。<br>
AttributeType … データ型<br>

| AttributeType | 型 |
| --- | --- |
| S | 文字列 |
| N | 数値 |

**■設計**<br>
テーブルは分けずに1つで。<br>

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
```

<br>
