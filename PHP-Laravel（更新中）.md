**バージョン対応表**
| Laravel | PHP |
| ---- | ---- |
| 6 | 7.2以降 |
| 8 | xxx |

## 導入
**Composer（PHPパッケージ管理プログラム）を利用する必要がある**<br>
` https://getcomposer.org/ ` > ` Download ` > WindowsInstaller > ` Composer-Setup.exe `<br>
` Composer-Setup.exe ` > Developer Mode チェックなし<br>

**Laravelインストール**<br>
コマンドプロンプト > コマンド ` composer global require laravel/installer `<br>
環境変数 > ` C:\Users\[ユーザ名]\AppData\Roaming\Composer\vendor\bin `<br>

**Laravelプロジェクト作成**<br>
コマンドプロンプト > コマンド ` cd プロジェクト配置場所 ` > ` laravel new laravelapp `<br>
※laravelappはプロジェクト名

**Laravelプロジェクト起動**<br>
まずcomposerのアップデート > コマンドプロンプト > コマンド ` composer update `<br>
次に暗号化キーを設定 > コマンドプロンプト > コマンド ` cd プロジェクト配置場所\laravelapp ` > ` php artisan key:generate `<br>
コマンドプロンプト > コマンド ` cd プロジェクト配置場所\laravelapp ` > ` php artisan serve `<br>

**接続確認**<br>
ここにアクセス ` http://localhost:8000/ `<br>