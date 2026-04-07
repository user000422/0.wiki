
【テンプレあり】Claude Code × DevContainerで作る、個人開発の最強プロジェクト管理術<br>
https://zenn.dev/uri_lab_417/articles/95dc930a9124de<br>

devcontainerからclaudeにログインできない<br>
https://qiita.com/itsmekodox/items/9f0c0af9aaa0bc6d7b42<br>

```
Dockerコンテナ接続でClaude使ってるんだけど
毎回初回のClaude認証でこの承認するクリックしても反応しないのはなぜだろう。

承認後にセッションバインディング（遷移元のチェック）のためにリダイレクトされるとき、
コンテナに阻まれてうまくいってない気がしますね〜

--local みたいなオプションなかったでしたっけ？
そっち使わないとダメなケースな気がします。

自動で開くブラウザだと承認クリックできないんで毎回URLコピペして別タブで承認してますｗ

おお！--localオプションというのはコンテナ接続のオプションです？
私VSCode使ってるんですが毎回どれ使うか探してしまう..多分開き方が違うんだろうな。。

いえ、Claude Codeの認証コマンドのオプションで、リダイレクト効かない環境向けのやつがなかったかなと。
うろ覚えなので調べていただけると🙏
無かったら別タブが正解ですｗ

なるほど！ありがとうございます！
```

Claude Codeを使用するには Max or Proプラン必須。<br>

https://status.claude.com<br>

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
```
<br>

```shell
# Exit
exit
```
<br>

WSL連携メモ vi compose.yaml
```
services:
  ap:
    build: ./
    container_name: sample-ap
    ports:
      - 8080:80
    tty: true
    volumes:
      - ${HOME}/.claude:/root/.claude-host:ro
    networks:
      - app-net
```
```shell
# マウント後

mkdir -p /root/.claude
cp -r /root/.claude-host/* /root/.claude/
curl -fsSL https://claude.ai/install.sh | bash
```

