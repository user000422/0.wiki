# コンテンツ
**■コンテンツタイプ**<br>
ひとつのコンテンツだけではなく、複数のコンテンツを効率的に管理することができる。<br>
コンテンツフィールドを設定することで自由な設計が可能になる。<br>
「content_type_id」はコンテンツの作成順に1から順に採番される。（テーブル「mt_content_type」）<br>

**■コンテンツフィールド**<br>
「Body」がリッチテキストエディタに該当する。<br>

<br>

# カスタムフィールド
カスタムフィールドとは、ブログ記事やカテゴリーなどに独自の入力項目を追加できる機能です。<br>
記事に元々ない項目を定義するイメージ。（食品サイトの記事に「在庫数」や「産地」等を定義する。）<br>

**ベースネーム**<br>
半角数字。記事内で重複不可。<br>

<br>

# コンテンツデータ
**■公開ステータスの種類**<br>
「公開（publish）」「非公開（unpublish）」「一時保存（draft）」「日時指定（future）」その他もあるが基本的には使わない。<br>

<br>

# アセット
**■アップロード最大容量を増やしたい（デフォルト20MB）**<br>
`/var/www/cgi-bin/mt/mt-config.cgi` に 「CGIMaxUpload 81920000」を追記。<br>

<br>

# Data API
メモ: 「fields」で絞り込むべき。SELECTのSELECTカラムのようなイメージ。「SELECT * FROM」はパフォーマンス悪いでしょ？<br>

**■QUERY PARAMETERSの解説**
| オプション | 内容 | 例 |
| --- | --- | --- |
| search | 検索する文字列 | |
| searchFields | 検索対象のフィールド名 複数の場合はカンマ区切り | |
| fields | 読み込むフィールド名 複数の場合はカンマ区切り | title,date,execept |
| limit | 読み込む件数（デフォルトは「10」） | |
| offset | 読み込みスキップする件数（デフォルトは「0」） | |
| sortBy | 並べ替えに使うフィールド | |
| sortOrder | 並び順 | |

<br>

**■実践**<br>
エンドポイント例）`http://localhost/cgi-bin/mt/mt-data-api.cgi/v1/authentication`<br>

**■Content Type Collection**<br>
管理者権限が必要。<br>

**■Searching entries**<br>
参考 https://www.movabletype.jp/documentation/mt7/designers-guide/search/contenttype/about-contenttype-search/<br>
記事の検索と思いきやコンテンツデータの検索にすることもできる。<br>

<br>

# Data API（User authentication by username and password）
パスワードはwebサービスパスワード。<br>

<br>

# Data API（Create Content Data）
「permalink」の指定不可能。<br>

<br>

# Data API（Update Content Data）
date（公開開始日） 更新可能。<br>
unpublishedDate（公開終了日） 更新可能。<br>

<br>

# Data API（Make a preview by id）
レスポンスはプレビュー画面のURL（`http://sample.jp/sample/mt-preview-kgin4g2sseg7e82fee.html`）。<br>
<br>

# Data API（Make a preview by data）
レスポンスはプレビュー画面のURL（`http://sample.jp/sample/mt-preview-kgin4g2sseg7e82fee.html`）。<br>
必須項目はなし。（「label」「id」も不要）
<br>

# Data API（Retrieve assets in the specified site）
Assets取得。<br>

**■項目メモ**<br>
fileName: 拡張子までのファイル名 ※暗号化されたファイル名文字列<br>
filePath: 拡張子までのファイルパス ※暗号化されたファイル名文字列 `/var/www/html/…`<br>
label: ファイル名.拡張子 ※本当のファイル名<br>
type: 「アセット」の文字列<br>

**■search**<br>
label以外は検索できない。（公式より）<br>

<br>

# Data API（Content Field Collection）
コンテンツフィールド取得。<br>

・3日間ハマった注意ポイント<br>
デフォルトでlimit=10。つまりコンテンツフィールドを10個以上とれない。

<br>
