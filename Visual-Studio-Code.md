# 基本操作

**■ショートカットキー**
| キー | 説明 |
| ---- | ---- |
| Ctrl + P | ファイル検索 |
| Ctrl + G | ジャンプ |
| Ctrl + J | ターミナル表示 |
| Ctrl + / | 選択範囲のコードをコメントアウト |
| フォルダ選択 + alt + shift + F | フォルダ配下検索 |
<br>

**・デバッグ中に式の結果を確認**<br>
式を選択 > 右クリック > 「デバッグコンソールでの評価」を選択<br>

<br>

**■拡張機能**<br>
とりあえず「Dev Containers」があればDockerコンテナへ接続できる。<br>
| 拡張機能 | 説明 |
| --- | --- |
| Git Lens | Git連携 |
| Intelephense | PHPコード解析 |
| Remote - WSL | WSL連携 |
| Remote - SSH | SSH接続 左下に接続用緑ボタン |
| Dev Containers | dockerr連携 ※旧名「Remote - Containers」|
| Python（Microsoftの） | Python開発に必須 |

<br>

## WSL 連携
■**前提**<br>
WSL2環境構築<br>
拡張機能のインストール（「Remote - WSL」）<br>

**■WSL2ウィンドウを開く**<br>
VSCode > 右下の緑ボタン > `新しい WSL ウィンドウ`<br>

<br>

# （応用）リモートデバッグ PHP
**■拡張機能**<br>
・Remote - SSH（ローカル側）<br>
・PHP Debug（リモート先）<br>

**■php.ini（リモート先）**<br>
下記を追加
```
[]
xxx
```
<br>

**■launch.json（リモート先）**<br>
xxxxx
```
"configurations": [
  {
    "name": "Listen for XDebug",
    ""
  },
```
