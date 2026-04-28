## プルリクエスト

**■事前準備**
```shell
# マージ先予定のブランチへスイッチ

# xxxxx
git pull

# 自分のブランチへ戻る
git switch [自分のブランチ]

# xxxxx
git merge [マージ先予定のブランチ]
#「Please enter a commit message to explain why this merge is necessary, especially if it merges an updated upstream into a topic branch.」
# :wq で終わり

# xxxxx
git push
```

<br>

## 一部のみ本番リリース

```shell
# 1. main最新化
git checkout main
git pull origin main

# 2. 本番リリース用ブランチ作成
git checkout -b release/20260427

# 3. 対象3件だけcherry-pick
git cherry-pick <課題Aのコミット>
git cherry-pick <課題Bのコミット>
git cherry-pick <課題Cのコミット>

# 4. テスト
php artisan test
# 必要なら画面確認、手動確認

# 5. push
git push -u origin release/20260427
```

<br>
