OAuth 2.0 全フローの図解と動画　https://qiita.com/TakahikoKawasaki/items/200951e5b5929f840a1f<br>
Laravel PassportのAPI認証を理解する　https://reffect.co.jp/laravel/laravel-passport-understand<br>
access tokenの保存　https://zenn.dev/sho03/scraps/f3f862cae20ff2<br>

**■Authorization Code Grant**<br>
認可のLaravelとクライアント用のLaravelプロジェクトを作成しなければならない。<br>
サービス連携に同意してください。画面をだしてもいいかも。<br>

**■Password Grant**<br>
```
grant type: password
client id  : 1
client secret : "xxxxxxxx"
user name : "xxx"
user pass : "xxx"

返却 : accesstoken, refreshtoken, expires-in
```
<br>

Personal Access Token は絶対違う。（クライアントがアクセストークンを作成する仕組みだから。）<br>


<br>


<br>
