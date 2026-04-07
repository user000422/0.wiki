# 概要
VSCodeからフォークされたAIエディターです。<br>
強み: コードの中身を簡単にAIに渡せる。<br>

■公式ドキュメント（ルール）: https://docs.cursor.com/context/rules<br>
AI エージェントの品質を決めるのはプロンプトではなく“振る舞い定義ファイル”だった<br>
  https://qiita.com/kajikawa256/items/8e770189e4c4d5dfad19<br>

おすすめサイト: https://note.com/nike_cha_n/n/ndf25541beba2<br>

Cursor Tab: オートコンプリート機能。Copilotよりも強力で、特に強力なメモリを活用し、完全な差分を提案してくれます。<br>

Cursor 1.0 で追加された非同期 AI エージェントやCursor AgentによるPRレビューなどの新機能を一通り試してみた<br>
https://dev.classmethod.jp/articles/cursor-1-0-new-feature-review/<br>

学生アカウントで登録すると 無料でPro版 が使えます。<br>

<br>

# Model
```
■ Cost（高 低）
Opus4.6 > GPT-5.4 > Composer2

Composer1: 精度良い 安い ※Sonnet4.5より正しい回答していた
Sonnet4.5: 精度良い 高すぎる

Composer2: 2026/03 自称「Claude Opus 4.6」を上回る。
```

<br>

# Dashboard（webマイページ）
**■Usage**<br>
Token使用量を確認。<br>

<br>

# コマンド
チャットを開く: `Ctrl + L`<br>
候補のソースを受け入れる: `tab`<br>

<br>

# 設定
**■ VsCodeのような左のツールバーを表示したい**<br>
`File` > `VS Code Settings` > 検索「activity」> 「Workbench > Activity Bar: Orientation」 > `vertical`<br>

<br>

# チャット
**■シンボル機能**<br>
「@」で色々なシンボルを使用可能。<br>

**■@web**<br>
技術関連以外の質問に対応。<br>

<br>

# Project Rules
中身は英語で記載すること（精度が上がる）。※要検証<br>
「.cursorrules」は非推奨であり将来廃止される。<br>

<br>

# .cursorignore
Cursor無視ファイルリスト<br>
プロジェクトルートに作成する。<br>

```shell
```

<br>

# メモ
**■良い使い方**<br>
コメントだけ書いてタブに作らせる。<br>

**■おすすめモデル**<br>
「claude-3.5-sonnet-YYYYMMDD」「o1-mini」<br>

**■チャットが長引くと精度が下がる**<br>
なのでチャットは1回で捨てるくらいが丁度いい。<br>

<br>
