# Git hooks
Gitのアクションをフックしスクリプトを自動実行する。<br>

Git hooksスクリプトディレクトリ `.git/hooks`<br>
ファイル名の「.sample」を外すとスクリプトとして機能します。<br>
用意されているものと、標準なのに用意されていないものがあります。<br>

| スクリプト | フック |
| --- | --- |
| post-merge | `git merge` `git pull` |

```shell
# post-merge を作成。
touch .git/hooks/post-merge
chmod 775 .git/hooks/post-merge
```
```shell
# post-merge 例 テキストファイルの所有者を変更
#!/usr/bin/sh
chown apache:apache /sample/sample.txt
```
<br>


<br>