## Dockerfile
Dockerコンテナの構成情報
```sh
# Dockerベースイメージ
FROM php:7.2-apache

# インストール
RUN xxx

# コピー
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