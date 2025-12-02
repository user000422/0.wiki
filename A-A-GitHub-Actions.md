# 概要
CI/CDは [ビルド] → [テスト] → [リリース] までを自動化します。<br>

CI（Continuous Integration）… 継続的インテグレーション<br>

CD（Continuous delivery）… 継続的デリバリー<br>

**■CI/CDの導入メリット**<br>
ヒューマンエラーを防ぐことができる。<br>

<br>

**■料金**<br>
パブリックリポジトリの場合は無料。<br>
プライベートリポジトリの場合は従量課金。（月ごとに無料枠有り）<br>
コストを抑えたい場合は「Ubuntu」を使用しましょう。<br>

<br>

```yml
name: ワークフロー名

on:
```
<br>

# GitHub Actions
汎用的なワークフローエンジン<br>

**■ワークフローファイル**<br>
yaml形式のワークファイルをリポジトリへ追加するだけで実行可能。

配置 `.github/workflows` ※ここ以外へ配置しても動作しません。<br>

```yaml
# ワークフロー名
name: sample

# イベント
on: push

# ジョブ（複数ジョブ可能）
jobs:
  # 1つ目のジョブ
  hello:
    # ランナー（ジョブの実行環境 ubuntu、windows、macの3種類から選択）
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello, world"
```

■on<br>
起動イベントを指定する。複数イベントの指定も可能。<br>
push … git push<br>

**■steps**<br>
stepsは複数指定可能。<br>
シェルコマンドの実行とアクションの呼び出しが可能。<br>

<br>

# Actions（アクション）
**■GitHub Marketplace**<br>
アクションを探すことができる。<br>
https://github.com/marketplace<br>


