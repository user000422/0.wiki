**クローン**<br>
`File` > `clone`<br>
Repository url … リモートリポジトリ、Parent Folder … クローン先フォルダ<br>

**コミット**<br>
`Local Changes` > `unstaged` から対象を `stage` > `commit subject` にコミットメッセージ > `commit`<br>

**ローカルの変更を破棄**<br>
`Local Changes` > 選択 > `Discard Changes`<br>

**gitignore** … git管理しないファイルを定義<br>
リポジトリ選択 > 右上の `Console`<br>
```bat
rem gitifnore作成
touch .gitignore

git add .
git commit 'create gitignore';
```
<br>

**マージ**<br>
mainブランチに切り替えて、マージしたいブランチを選択 > `merge into`<br>