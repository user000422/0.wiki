# 設計思想
参考: https://github.com/alexeymezenin/laravel-best-practices/blob/master/japanese.md<br>
LaravelでどのようにrouteとControllerを設計するかの一つの解としてはRESTにしたがって構築するのが良いとされています。<br>
バリデーションはコントローラで行わずフォームリクエストを使用すること。<br>
サービスクラスの運用ルールはある程度決めた方がよい。何でもかんでも詰め込めるから危険。<br>
クエリビルダや生のSQLクエリよりもEloquentを優先して使い、配列よりもコレクションを優先する。<br>


<br>

# パフォーマンス改善
LaravelおよびPHPのバージョンを最新にすること。<br>

<br>
