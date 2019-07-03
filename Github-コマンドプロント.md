研修中のみ使えるフォルダパスコピペ用<br>
cd Desktop/workspace/workspace-yoshida<br>
cd c:/Users/user/Desktop/workspace-yoshida<br>

チーム開発でcloneするときの<br>
`git clone https://github.com/internousdevwork/jaguar`<br>

<h2>git clone</h2>

`cd フォルダ位置パス` ※アップロード等で使う階層より1つ上<br>
　↓<br>
`git clone https://github.com/アカウント名/リポジトリ名`<br><br>

<h2>連携</h2>

`cd フォルダ位置パス`<br>
　↓<br>
`git config user.name "ユーザー名"`<br>
　↓<br>
`git config user.email "メールアドレス"`<br><br>

<h2>リポジトリへアップロード</h2>

ローカルフォルダのtest -> 「.metadata」を削除してからアップロード<br>
`cd フォルダ位置パス`<br>
　↓<br>
`git add --all`<br>
　↓<br>
`git commit -m "コメント"` ･･･ 好きなコメントを入力<br>
　↓<br>
`git push`<br><br>

<h2>エラーが出た場合</h2>

`git remote set-url origin http://アカウント名:パスワード@github.com/アカウント名/test`<br><br>