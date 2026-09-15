# 概要
ソフトウェア開発のすべてのフェーズで、生成AIを活用する開発手法です。<br>

<br>

# 導入
CLAUDE.md（AGENTS.md）の整備。<br>

<br>

# 目標
AIが理解しやすい、適応しやすい動線を作る必要がある。<br>
つまり適当な名前や適当な構成は許されない。<br>

<br>

# AIで対応できない領域
Git管理。<br>
AIが散らかしたコードを「人間が保守可能な美しい構造」に維持・整理する庭師（ソフトウェアアーキテクト）の需要は、これから爆発的に高まります。<br>
関数の再利用性に弱すぎる。<br>

<br>

# ルール
SOLID原則<br>
インデントルール<br>
HTML: インラインスタイルを使用しない。<br>
バックエンド: ハードコーディング禁止。<br>

<br>

# 課題
2026/8/26 「動くコード」と「正しいソフトウェア」は違う<br>
https://qiita.com/nogataka/items/272a9020c2d7da0d3373<br>

2026/6/22 Claude Code vs Codex CLI どっちを選ぶべき？違いと使い分けを解説<br>
https://zenn.dev/tmasuyama1114/books/claude_code_basic/viewer/claude-code-vs-codex-cli<br>

2026/6/8 GitHub Copilotへの見解<br>
https://qiita.com/yahari/items/4b07a9177714b6f4e6cb<br>

2026/04/18: 決定版 Vscode（cloudecode）+ webサーチはGPT<br>

vibe code cleanup specialist<br>
https://note.com/k_kunimitsu/n/n6eadbc4a7659<br>

自分で開発できない人がどうやってAIのアプトプットを判断するの？問題<br>

作業者の作業スピードが速くなる → 大量のレビューが来る → レビュアー過労死<br>

レビュー: 1段階目をAI、2段階目を人間という手法が流行る（Lineヤフー等）<br>

コード生成が高速化しても、レビュー・テスト・デバッグが追いつかなければ、デリバリー速度は上がりません。<br>
生産性はパイプライン全体で決まります。<br>

AIの提案が「正しそうに見える」ことが問題を悪化させます。<br>
明らかに間違っていれば即座に却下できますが、「95%正しい」提案は検証に最も時間がかかります。<br>

「約9割の開発者がAIツールで遅くなっている」は本当か ── AI開発ツールの生産性パラドックスを検証する<br>
https://qiita.com/nogataka/items/d0fd2f4a9aedd01eba5c<br>

<br>

# Vibe Coding
```
■ 向いてる
使い捨てスクリプト
個人プロジェクト
小規模な内製ツール

■ 向いていない
本番環境のサービス
チーム開発で他人がコードを読む必要があるサービス
長期保守が必要なシステム
```
<br>

# その他
Cursor・Windsurf・Claude Code — 「どれが最強か」より「いつ何を使うか」を考える【2026年春版】<br>
https://qiita.com/AI-SKILL-LAB/items/e9ebe3e44e6d51935a21<br>

【GitHub】GitHubは低品質なユーザによるContributeを拒否する仕様を検討・実装中<br>
https://qiita.com/rana_kualu/items/78fdef38b201985cb0d9<br>

**■Claude codeは大規模開発に向かないの？**<br>
https://www.youtube.com/shorts/GQY7aJUSC5s<br>
<br>

```
■プログラム
・関数名とロジックが正しい関係にあること
NG: getDataなのにgetして設定してみたいなのは最悪

■開発・レビュー
プルリク前にAIにレビューしてもらうことが必須
→ それ用のプロンプトを作成して共有するのが有用。

■コンテキスト
AIはSeederも確認する。
そのためSeederの内容が適当だった場合、プログラムもおかしくなる。

■DB
・カラム
カラム名はかならず小文字にすること。
適切なカラム名にすること。略語は禁止。
これに反論してくる意見は全て無視で良い。カラムのベストプラクティスでもあるし、AI駆動の観点でもこれが100点。

データ型がかなり重要になる
数値の文字列型とかふざけたことはNG

モデルクラスやマイグレーションファイルの適切さが強烈に効いてくる。
どんなAIでもここを基軸とするため。
```