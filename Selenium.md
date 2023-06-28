# 導入
一般的にはアプリケーションサーバで完結させる。（クライアントのブラウザでキャプチャではない）

**■Seleniumバージョン別動作環境**
| ver | Java | Python |
| --- | --- | --- |
| Selenium3 | Java8 | |
| Selenium4 | Java11 | Python3 |
<br>

■すべてアプリケーションサーバで完結させる手順
```
■GoogleChrome
yum install https://dl.google.com/linux/direct/google-chrome-stable_current_x86_64.rpm

■ChromeDriver
cd /usr/local/src
wget https://chromedriver.storage.googleapis.com/114.0.5735.90/chromedriver_linux64.zip
unzip chromedriver_linux64.zip
mv chromedriver /usr/local/bin/
```

<br>

**■（クライアント側）ChromeDriver**<br>
自身の使用しているChromeのバージョンと同じバージョンのChromeDriverをダウンロード<br>
バージョンの最初だけ一致させること（例:114<br>
https://chromedriver.chromium.org/downloads<br>
ダウンロードしたChromeDriverを格納 公式より `C:\WebDriver\bin\chromedriver.exe`<br>
環境変数を設定（PATH）`C:\WebDriver\bin`<br>
コマンドプロンプトで `chromedriver.exe --version` 表示されたら成功<br>

<br>

**■（クライアント側）Selenium Server（selenium-server-standalone）**<br>
※事前にJavaのインストールをしていない場合、Javaのインストールが必要（Java 11）<br>
https://www.selenium.dev/downloads/<br>
「selenium-server-[最新バージョン].jar」をダウンロード<br>
ダウンロードしたjarを格納 `C:\SeleniumServer\selenium-server-standalone-2.47.1.jar`<br>

<br>

# 起動
**■（クライアント）Selenium Server**<br>
コマンドプロンプト `java -jar C:\SeleniumServer\selenium-server-4.10.0.jar standalone`<br>




