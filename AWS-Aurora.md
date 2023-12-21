# 基本情報
`RDS`のサービスです。<br>

<br>

# 作成
**■事前準備**<br>
VPCを作成しておくこと。<br>
`VPCの設定` > `DNS設定` > 「DNSホスト名を有効化」。<br>

`RDS` > `データベースの作成`<br>
`エンジンのオプション : Aurora（MySQL）`

<br>

# 応用
**■Lambdaと連携したい**<br>
まずはLambdaをAuroraと同じVPCにする。<br>
`RDS` > `アクション` > `Lambda接続のセットアップ`<br>

<br>
