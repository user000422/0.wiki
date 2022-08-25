## Dockerfile
Dockerコンテナの構成情報
```sh
# Dockerベースイメージ
FROM php:7.2-apache

# 実行コマンド
# && … コマンドを分別（一区切り）
# \ … コマンドを続ける（Dockerfileで改行したいがコマンドを続けたい場合に指定）
RUN mkdir sampleDir

# コピー
# ホスト側は上位ディレクトリを指定できない（「../」は禁止）
COPY xxx

# コンテナ最初のパス（起動時のカレントパス
WORKDIR /sample
```
<br>

## docker-compose.yml（ComposeFile）
```yml
version: '2'
```
<br>

## devcontainer.json（VSCode用）
```
```
<br>