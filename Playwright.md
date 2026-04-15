# 概要
**■TypeScript**<br>
公式がトップにもってきてる。Laravel（Node.js）と相性が良い。<br>

<br>

# 導入
**■Node.js**<br>
インストール（2025/05時点: ver.22）

**■Playwright**<br>
インストール用フォルダを作成。<br>
インストール用フォルダへ移動。<br>
インストール `npm init playwright@latest` <br>
> 全てEnterで良い<br>

<br>

# コマンド
```shell
# ★【基本】カレントをPlaywrightインストールフォルダにすること ※でないとインストールが始まる
cd C:\Playwright

# テスト実行（headed ブラウザ起動）
npx playwright test --headed
# UIモード実行
npx playwright test --ui
```

<br>

## playwright.config.ts
```typescript

```

<br>

# 構文
```typescript
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {

    // スクリーンショット
    await page.screenshot({ path: 'sample.png' });
    await page.screenshot({ path: 'sample.png', fullPage: true }); // フルサイズ

    // ページ遷移
    await page.goto('https://sample.com');

    // クリック ※ベストプラクティスより、「getByRole」で人間が認識するボタンの文字をベースにする（セレクタNG）
    await page.getByRole('button', { name: '検索' }).click();

    // 入力（テキストボックス）
    await page.locator('#login-code').fill('Hello');

    //【アサーション】URL確認（ページが指定された URL に移動されていることを確認）
    await expect(page).toHaveURL('https://google.com');

    //【アサーション】要素が表示されていることを確認
    await expect(page.locator('#btn-sample')).toBeVisible();
});
```
<br>

■ 並行実行
```typescript
test.describe('group1', () => {
});

test.describe('group2', () => {
});
```
<br>

# 設定ファイル
`playwright.config.ts`
```typescript
// 対象ブラウザを設定（不要なブラウザ設定はコメントアウトすること）
projects: [
    // 割愛
],
```

# E2Eテスト
ユーザーの使用シナリオに基づいて、アプリケーションの開始から終了までの全プロセスをテストする手法です。<br>

<br>

