# ライブラリ

| ライブラリ名 | 種別 | 備考 |
| --- | --- | --- |
| os | 標準 | |
| time | 標準 | |
| json | 標準 | |
| pytest | サードパーティー | |
| | | |
| | | |
| | | |
| | | |

<br>

# venv
**■仮想環境の作成**<br>
`python3.11 -m venv env` 「env」が仮想環境を格納するディレクトリ<br>

**■仮想環境の有効化**<br>
OSによってコマンドが異なる<br>

<br>

# Flake8
静的コード解析ツール<br>
公式ドキュメント : https://flake8.pycqa.org/<br>
PEP8に準拠しているか、不具合のもとになる箇所がないかを解析する。<br>
インストール `pip install flake8`<br>

■使用方法<br>
コマンドラインで対象のPythonファイルを指定するだけ `flake8 /sample/target.py`<br>
