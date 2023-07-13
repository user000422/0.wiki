# ライブラリ

| 種別 | ライブラリ |
| --- | --- |
| 標準 | os, time, json, random, datetime |
| サードパーティー | cx_Oracle, paramiko, sshtunnel, pytest, dateutil, flake8 |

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

これは…コードレビューに使える…！<br>


