# 概要
PHPのパッケージ管理ツール<br>

<br>

# 導入手順
```shell
# 準備
cd /usr/local/bin # 移動

# ダウンロード
curl -sS https://getcomposer.org/installer | php

# リネーム
mv /usr/local/bin/composer.phar /usr/local/bin/composer

# バージョン確認
composer -V
```
```shell
# 2023.11 実務で導入した際の手順（RHEL8 PHP8.2）
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

# 「/usr/local/bin」はデフォルトPATHとかいうサイトが多いが全くそんなことなかった本当に鬱陶しい
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```
<br>

# コマンド
```shell
# バージョン確認
composer -V

# パッケージ一覧確認
composer show
```

<br>

# パッケージのインストール
`composer.json` にパッケージを記述してインストールする必要がある<br>


