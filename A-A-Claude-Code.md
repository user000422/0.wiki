# 概要
Claude Codeを使用するには Max or Proプラン必須。<br>

https://status.claude.com<br>

【テンプレあり】Claude Code × DevContainerで作る、個人開発の最強プロジェクト管理術<br>
https://zenn.dev/uri_lab_417/articles/95dc930a9124de<br>

Claude Code入門 #1: インストールから使える初期設定まで<br>
https://qiita.com/dai_chi/items/6fec068d23caadea53df<br>

Claude Code × CI/CD｜コードレビュー・テスト・デプロイを自動化するパイプライン設計<br>
Github Actions<br>
https://start-link.jp/hubspot-ai/ai/claude-code-practice/claude-code-cicd-automation<br>

```shell
# インストール（Linux）
curl -fsSL https://claude.ai/install.sh | bash

# 対話セッションを開始
claude

# コツ https://zenn.dev/uri_lab_417/articles/95dc930a9124de
# ターミナルに表示されるURLをブラウザで開く → F12 → 承認
# リロードが止まらない場合は F12のネットワーク → http://localhost:41241/callback?code=[ここをコピーして使う]
# ★ ターミナルに出力されているURLをコピーして利用するとブラウザからうまくコールバックしてくれる

# Use Claude code's terminal setup?
yes

# Security guide
# 1. Yes, I trust this folder
1 Enter
```

```
■ WSL（Ubuntuの場合）
# インストール（Linux）
curl -fsSL https://claude.ai/install.sh | bash

# Pathの設定
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc && source ~/.bashrc

# 対話セッションを開始
claude

# CLAUDE.mdの作成
/init
```
<br>

# CLAUDE.md
最初に作成しよう。<br>
配置場所によって役割が異なります。<br>
作成場所はプロジェクトルートディレクトリ。<br>
CLAUDE.mdはすべてのセッションで読み込まれるため、広く適用されるもののみを含めます。<br>
ドメイン知識またはときどきのみ関連するワークフローについては、代わりに skills を使用します。<br>

<br>
