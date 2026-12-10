## PowerShell で Docker操作
```shell
# コンテナに入る
docker exec -it <コンテナID or コンテナ名> /bin/bash
```
<br>

## 容量削減
```
# コマンド 確認
du -xhd1 /root 2>/dev/null | sort -hr

# 自身のなかで効果のあった安全なコマンド
npm cache clean --force # npmキャッシュクリア
du -sh /root/.npm # npm容量確認
```

<br>

## Dockerコンテナで起動したWebアプリをスマートフォンで確認したい
1. ローカル（windows）に「Cloudflare Tunnel」をダウンロード
2. Webアプリを起動（php artisan serve 等）
3. PowerShellで「Cloudflare Tunnel」を起動
4. スマートフォンでアクセス可能

```shell
# 起動例
C:\Cloudflared\cloudflared-windows-amd64.exe tunnel --url http://127.0.0.1:8000
```

<br> 

## Dockerfile（RHEL + PHP8.1 Laravelの下地）
```Dockerfile
FROM redhat/ubi9:latest

# Utility
RUN dnf -y install unzip

# Apache
RUN dnf -y install httpd

# PHP
RUN dnf -y install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm \
&& dnf -y install https://rpms.remirepo.net/enterprise/remi-release-9.rpm \
&& dnf -y module install php:remi-8.1

# PHP module
RUN dnf -y install php-zip

# Composer
RUN curl -sS https://getcomposer.org/installer | php \
&& mv composer.phar /usr/local/bin/composer \
&& chmod +x /usr/local/bin/composer

# Edit httpd.conf
RUN sed -i 's/#ServerName www.example.com:80/ServerName localhost:80/g' /etc/httpd/conf/httpd.conf

WORKDIR /

```
<br>

# MySQL
```yaml
version: '3'

services:
  db:
    image: mysql
    restart: always

    # 環境変数
    environment:
      MYSQL_PASSWORD: password
      MYSQL_ROOT_PASSWORD: password  # root用パスワード ※なぜか必須
    ports:
      - "3306:3306"
```
<br>

