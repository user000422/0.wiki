# 概要
新規アプリケーション作成は（よほど特殊な専門コンポーネントじゃない限り）、Spring Boot推奨。<br>
日本の各IT業態のプロジェクトにおいても新規開発なら間違いなく「Spring Boot」。<br>
銀行・保険・大企業で多用。企業システム向け。<br>
2026/01 現場ベテラン「今だとAPIとバッチで採用することが多い。」<br>

https://spring.io/projects/spring-boot#support
| ver | Java | OSSサポート終了 | エンタープライズサポート終了 |
| --- | --- | --- | --- |
| 2.7 | 16 | 2023/06 | 2029/06 |
| 3.5 | 17 | 2026/06 | 2032/06 |
| 4.1 | x | 2027/06 | 2028/06 |

※JavaとPHPの違いおさらい<br>
PHPと異なりアプリケーションサーバという概念がある。（アプリケーションでステータスを保持する仕組み）<br>

【良記事】Spring Boot 開発備忘録 基本構成・画面表示編<br>
https://qiita.com/NOMAN551/items/8bde1381e3f2ec1523da<br>

勉強に最適最強動画<br>
https://www.youtube.com/@spring1657/videos<br>

<br>

# 特徴
Spring Bootでは、Javaのアノテーションと自動設定によって、ほとんどのXML設定が不要になります。<br>
通常、JavaアプリはTomcatなどを外部にインストールし設定しないとアプリが動かないが、Springbootはアプリ内にWebサーバーが組み込まれているので簡単にWebアプリが動きます。<br>

<br>

**■毎日java触ってるプロ米国人のチュートリアル**
```
1 - [https://start.spring.io/ ](https://start.spring.io/)で、プロジェクト作る
2 - SpringBoot にインポート
3 - Spring 内で依存関係を追加/削除 (または MVN リポジトリに直接アクセス)。
4 - Postgres でちょっと DB 作る
5 - コード書く
```

<br>

# 開発
**■IDE（IntelliJ IDEA）**<br>
海外では頭10個くらい抜けたシェア。有料は高額。<br>
Git連携がとても便利。<br>
無料版はVue.jsのプラグインに対応していない。<br>

Spring Tool Suite … Eclipseベースの統合開発環境<br>

「Eclipse」には、「Spring Boot」が標準搭載されているため、「Eclipse」をインストールするとあわせて「Spring Boot」の開発環境の構築も行えます。<br>

**■DI**<br>
DIを理解し利用すること。これができていないとそもそもアンチパターン。<br>

**■テンプレートエンジン**<br>
Thymeleaf … SpringBootのデファクトスタンダード。<br>
対抗は「JSP」「Freemarker」だが、デファクトスタンダードに勝るものはないでしょう？<br>

<br>

**■ディレクトリ構成**
| | Path |
| --- | --- |
| xxx | `src/main/java` |
| xxx | `src/main/resources` |

<br>
