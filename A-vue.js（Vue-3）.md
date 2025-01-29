# 概要
JavaScriptのUIフレームワーク。<br>
コンポーネント思考。<br>

Vue2のサポートは「2023年12月31日」に終了しました。（公式）<br>

公式チュートリアル : https://ja.vuejs.org/tutorial/#step-1<br>

**★★★ props が 優秀なコードの心臓 ★★★**<br>

Vue3からTypescriptが推奨となった。<br>
vue3系 大規模なサービスでも使える仕様になった。<br>

**■Composion API**<br>
Vue3から登場。<br>
ロジックごとに切り出すことが可能な関数ベースのAPI。<br>
1回書いたソースコードを場面に合わせながら使い回すことができる。<br>
綺麗なコードで運用が楽に。<br>
大規模開発に対応するため出現。<br>

**■単一ファイルコンポーネント（SFC（single file components））**<br>
HTML、CSS、JavaScriptを単一のファイルに収めたものです。<br>

**■Typescriptとの相性**<br>
Typescriptを使うならvuexよりpinia。<br>
pinia … tsフレンドリーな状態管理ツール。<br>

状態管理機能 `provide/inject` がかなり便利で使いやすい。<br>

<br>

# 導入
**■Laravel11**<br>
```shell
// Node.js導入済み
// インストール
npm install --save-dev @vitejs/plugin-vue
```

<br>

# プログラミング
前提: `SFC` + `Composion API` + `Typescript`<br>
**★★★ props が 優秀なコードの心臓 ★★★**<br>
公式: `reactive` より `ref` 推奨。<br>

```vue
<!-- setup : SFCでComposion APIを使用可能に -->
<!-- lang="ts" : SFCでTypescriptを使用可能に -->
<script setup lang="ts">

// import
import { ref } from 'vue'

// ref: リアクティブな変数
const sampleValue = ref('Hello') // 値の初期化
const result = sampleValue.value // 値の取得
sampleValue.value = 'Bye'        // 値の再代入

</script>

<!-- template -->
<template>
  <!-- 値の設定 -->
  <span>{{ sampleValue }}</span>
</template>
```

