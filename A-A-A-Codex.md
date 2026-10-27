# 概要
OpenAIが開発したコード生成に特化したAIエンジン。<br>

Codexの許可がめんどくさい！なぜ毎回承認を求められる？YES地獄を安全にスキップする具体策<br>
https://ai-rise.net/column/codex-approval-bypass/<br>

レビュー？ `/codex:review`<br>
https://qiita.com/tomada/items/6c11d5c4750ba2724fdf<br>

<br>

## 2026-09-25 バージョンアップ不具合対応
```shell
Error: failed to record pid-managed app-server process 5594 startup: failed to invoke ps for pid-managed app server: No such file or directory (os error 2)

# Docker UBI の場合
# Install ps
dnf install procps-ng
```
<br>

# 導入

```shell
# Codex インストール
npm i -g @openai/codex
# Codex バージョン確認
codex --version

# node未導入の場合
# 2026/05 ver.22 を選択
dnf module enable nodejs:22
dnf install nodejs
node -v
# npm インストール
dnf install -y npm
```

<br>

# 基本操作
altで改行。<br>

```shell
# 起動
codex

# バージョンアップデート
npm i -g @openai/codex@latest

# AGENTS.md 作成
/init

# モデルの切り替え
/model

# ステータス確認（モデル ディレクトリ 使用量）
/status

/clear # 会話のリセット

# ファイル指定
@sample/test.txt
```

<br>

## AGENTS.md

<br>

## 承認が手間すぎる
dockerの設定を見直すのが適切な対応であるが、下記で一時対応可能。（セッション内のみ）
```shell
/permissions

Full access
```

<br>



