# 基本情報
試験会場 : ICTテストセンター町屋校（予約ほとんど空 土日17:00頃の枠がある 学割額で振り込むこと）<br>

https://qiita.com/y-vectorfield/items/acc103197165a8788c8c<br>
https://nanmemo.com/python3_test_jissen#toc5<br>

★ 特におすすめサイト https://python-basic.com/ （模擬試験アプリ）<br>
上級の問題は本番試験のレベルと同じぐらいかやや簡単ぐらいのレベル感でした。<br>
合格するには本アプリの上級試験で正解率90%程度の理解度が必要だと思われます<br>

外部ライブラリは試験に出題されない（標準ライブラリのみ）<br>

本当か分からないが公式で出題を出している<br>
https://www.pythonic-exam.com/exam/jissen<br>
重要な章 : 3、4、6、9、16<br>
出題なし（本の章対応） : 7、12、15、19<br>

**■理解が浅い**<br>
2章 : 仮想環境を作成する<br>
3章 : 内包表記、ジェネレーター式<br>
3章 : ジェネレーター<br>
3章 : デコレーター<br>
4章 : Dataclass<br>
5章 : 型ヒント<br>

<br>

# 3章
**■位置引数** … 関数呼び出し時の引数の順番が関数の引数の順番に対応する。<br>
**■キーワード引数** … 関数呼び出し時に「引数名=値」の形で関数の引数に対応する。引数の順番は問わない。<br>
位置引数とキーワード引数を混在させる場合は、位置引数を先に記述する必要がある。<br>

```python
def sample_func(color, num):
    pass

# 位置引数
sample_func('red', 10)

# キーワード引数
sample_func(num=10, color='red')
```

<br>


