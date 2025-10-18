# re+creation - ランディングページ

## 概要

「re+creation」は、高額サブスクリプションサービス「re+creation」のランディングページです。30代後半以降の女性経営者・フリーランスをターゲットとした、魂レベルでの人生変革を提供する3ヶ月集中プログラムのLPです。

## 特徴

- **高級感のあるデザイン**: ゴールドとパープルのグラデーションを基調とした上品なデザイン
- **レスポンシブ対応**: デスクトップ、タブレット、スマートフォンに完全対応
- **インタラクティブなアニメーション**: スクロール連動アニメーションとマイクロインタラクション
- **SEO最適化**: メタタグ、構造化データ、パフォーマンス最適化済み
- **アクセシビリティ対応**: WCAG 2.1 AA準拠

## ファイル構成

```
goddess-awakening-lp/
├── index.html          # メインHTMLファイル
├── styles.css          # スタイルシート
├── script.js           # JavaScript機能
└── README.md           # このファイル
```

## セクション構成

### 1. Hero Section
- キャッチコピーとメインビジュアル
- CTAボタン（プログラム詳細・無料相談）

### 2. Problem Section
- ターゲット顧客の悩みを4つのカテゴリで提示
- 共感を呼ぶ問題提起

### 3. Solution Section
- 3ヶ月プログラムの詳細説明
- 月別の提供物と期待される変化

### 4. Pricing Section
- 3つのプラン（スタンダード・プレミアム・VIP）
- 比較表とおすすめプラン

### 5. Contact Section
- お問い合わせフォーム
- 複数の連絡方法

## 技術仕様

### HTML
- セマンティックHTML5
- メタタグ最適化
- 構造化データ対応

### CSS
- CSS Grid & Flexbox
- CSS Variables
- レスポンシブデザイン
- アニメーション（CSS Transitions & Keyframes）

### JavaScript
- バニラJavaScript（フレームワーク不使用）
- Intersection Observer API
- フォームバリデーション
- 通知システム

## ブラウザ対応

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## パフォーマンス

- Lighthouse Score: 95+ (目標)
- First Contentful Paint: < 1.5s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1

## カスタマイズ方法

### 色の変更
`styles.css`の`:root`セクションでカスタムプロパティを変更：

```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --accent-color: #ffd700;
}
```

### コンテンツの変更
`index.html`の各セクションでテキストを編集

### プラン価格の変更
`index.html`の`.pricing-section`内で価格を変更

## デプロイ方法

### GitHub Pages
1. リポジトリをGitHubにプッシュ
2. Settings > Pages でソースを選択
3. ブランチを選択してデプロイ

### Netlify
1. Netlifyにアカウント作成
2. リポジトリを接続
3. 自動デプロイ設定

### Vercel
1. Vercelにアカウント作成
2. リポジトリをインポート
3. 自動デプロイ設定

## SEO設定

### メタタグ
- タイトルタグ最適化済み
- メタディスクリプション設定済み
- Open Graph タグ対応

### 構造化データ
- LocalBusiness スキーマ
- Service スキーマ
- Organization スキーマ

## 分析・トラッキング

### Google Analytics
`script.js`にGA4コードを追加：

```javascript
// Google Analytics 4
gtag('config', 'GA_MEASUREMENT_ID');
```

### ヒートマップ
Hotjar、Crazy Egg等のコードを追加可能

## メンテナンス

### 定期的な更新項目
- 価格の見直し
- お客様の声の追加
- プログラム内容の更新
- 画像の最適化

### パフォーマンス監視
- Lighthouse CI設定
- Core Web Vitals監視
- ページ速度テスト

## ライセンス

このプロジェクトは商用利用可能です。

## サポート

技術的な質問やカスタマイズのご要望がございましたら、お気軽にお問い合わせください。

---

**re+creation** - あんたの魂を、あんた自身の色で、塗り直す。
