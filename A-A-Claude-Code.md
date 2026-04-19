# 概要
Claude Codeを使用するには Max or Proプラン必須。<br>

https://status.claude.com<br>

【テンプレあり】Claude Code × DevContainerで作る、個人開発の最強プロジェクト管理術<br>
https://zenn.dev/uri_lab_417/articles/95dc930a9124de<br>

```shell
# インストール（Linux）
curl -fsSL https://claude.ai/install.sh | bash

# 対話セッションを開始
claude

# https://zenn.dev/uri_lab_417/articles/95dc930a9124de
# ★Dockerの場合: ターミナルに出力されているURLをコピーして利用するとブラウザからうまくコールバックしてくれる

# Use Claude code's terminal setup?
yes

# Security guide
# 1. Yes, I trust this folder
1 Enter
```
<br>

# CLAUDE.md
`<プロジェクトディレクトリ>/CLAUDE.md`<br>
結論: CLAUDE.mdにはできる限りなにも書かない。毎セッション呼び出されるため。<br>
アメリカエンジニア「短ければ短いほど良い。」<br>
最初に作成しよう。<br>
配置場所によって役割が異なります。<br>
作成場所はプロジェクトルートディレクトリ。<br>
CLAUDE.mdはすべてのセッションで読み込まれるため、広く適用されるもののみを含めます。<br>
ドメイン知識またはときどきのみ関連するワークフローについては、代わりに skills を使用します。<br>
より精度を高めたいのであれば、100行（1500単語）程度に収めるのが良さそうです。<br>

```shell
## 基本情報

## 回答スタイル
- [チャットのやりとりで禁止してほしいこと]

## コーディングルール
```
<br>

# SKILL.md
`<プロジェクトディレクトリ>/.claude/skills`<br>
必要なときだけオンデマンドで読み込まれる知識・指示モジュール。<br>
関連内容の時に自動で呼び出される。<br>
コンテキスト節約（トークン削減）に役立つ。<br>

<br>

# 基本
VSCode: ターミナルを縦にして右に配置。<br>

```shell
# context情報確認
/context

# contextクリア 開放
# やり取りが一区切りついたら必ず行うこと
/clear

# ファイル指定
@sample.txt
```

<br>

