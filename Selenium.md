# 導入
一般的にはアプリケーションサーバで完結させる。（クライアントのブラウザでキャプチャではない）

**■Seleniumバージョン別動作環境**
| ver | Java | Python |
| --- | --- | --- |
| Selenium3 | Java8 | |
| Selenium4 | Java11 | Python3 |
<br>

■すべてアプリケーションサーバで完結させる手順
```shell
# GoogleChrome
yum install https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm

# ChromeDriver
# インストールしたGoogleChromeのバージョンと同じバージョンのChromeDriverをダウンロード
# バージョンの最初だけ一致させること（例:114
# URL https://chromedriver.chromium.org/downloads
cd /usr/local/src
wget https://chromedriver.storage.googleapis.com/114.0.5735.90/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
mv chromedriver /usr/local/bin/

# Python3（インストールされていない場合）
yum install python3

# Selenium Server
pip3 install selenium

# 日本語フォント
yum install ipa-gothic-fonts ipa-mincho-fonts ipa-pgothic-fonts ipa-pmincho-fonts

# composer
cd /usr/local/bin
curl -sS https://getcomposer.org/installer | php
# 拡張子を削除
mv /usr/local/bin/composer.phar /usr/local/bin/composer
```

<br>

# 開発
```py
from selenium import webdriver
```
<br>



