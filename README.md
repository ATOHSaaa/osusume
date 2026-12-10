# First Books（osusume）

Web上の書籍おすすめ記事を分析し、言及頻度に基づくランキングで小説・漫画を紹介する静的サイトです。

## 公開URL

- **本番サイト（カスタムドメイン）:** [https://first-books.tadeku.net](https://first-books.tadeku.net)  
  - 2026-12-10 時点: トップページ・RSS とも **HTTP 200**（`server: GitHub.com`、HTML / XML を確認）
  - `src/lib/constants.ts` の `SITE_URL` および `public/CNAME`（`first-books.tadeku.net`）と一致
  - GitHub Pages API: カスタムドメイン `first-books.tadeku.net`、`build_type: workflow`、公開（`public: true`）
- **GitHub Pages のデフォルト URL:** [https://atohsaaa.github.io/osusume/](https://atohsaaa.github.io/osusume/) → カスタムドメインへ **301 リダイレクト**（到達確認済み）
- **デプロイ:** `main` への push 時に GitHub Actions が `npm run build` し、GitHub Pages へ公開（[`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)）
- **GitHub リポジトリ:** [https://github.com/ATOHSaaa/osusume](https://github.com/ATOHSaaa/osusume)（説明文・homepage・topics は未設定）

## 主な機能

### おすすめランキング記事

- **作家別** — 特定の作家に関するWeb上のおすすめ記事を集め、作品名の言及回数を集計したランキング（最大10作品）
- **ジャンル別** — ジャンルテーマごとの同様のランキング
- **漫画** — 漫画向けのランキング記事
- 各記事には参照した外部記事（出典）へのリンクを掲載（[`src/pages/about/index.astro`](src/pages/about/index.astro) の説明に準拠）
- 記事本文は MDX で [`src/content/articles/`](src/content/articles/) に格納

### 文学賞・新人賞

[`src/lib/awards/registry.ts`](src/lib/awards/registry.ts) で定義された各賞について、受賞作・候補作（対応する賞のみ）・受賞作家などを一覧表示します。ハブ上のカテゴリは次のとおりです。

- 文学賞
- ミステリー・推理文学賞
- SF賞
- 歴史・大衆文学賞
- ノンフィクション賞
- 五大文芸誌の新人賞
- その他の新人賞

賞ごとのデータは [`src/data/`](src/data/) の JSON を参照します。回別の詳細ページ（例: `/awards/{slug}/{session}/`）もあります。

### その他

- トップページでの**作家名・ジャンル検索**（[`src/components/HomeSearch.astro`](src/components/HomeSearch.astro)）
- **RSS**（`/rss.xml`）、**サイトマップ**（`/sitemap.xml`）、**robots.txt**
- 記事・賞向けの **OG 画像**生成（`src/pages/og/`）
- 静的ページ: このサイトについて（`/about/`）、お問い合わせ（`/contact/`）、プライバシーポリシー（`/privacy/`）
- 書籍リンクは Amazon アソシエイトを利用（サイト内表記あり）

## 使い方（サイト訪問者向け）

1. [https://first-books.tadeku.net](https://first-books.tadeku.net) を開く
2. トップの検索欄から作家名やジャンルで記事を探す
3. 「作家別のおすすめ」「ジャンル別」「漫画」「文学賞」などの一覧から記事や賞ページへ進む
4. 更新情報の購読には RSS（`/rss.xml`）を利用できる

ランキングの考え方・Amazon リンクについては [`/about/`](https://first-books.tadeku.net/about/) を参照してください。

## ローカルでの動かし方

### 要件

- **Node.js 22**（CI の [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) で使用）
- npm（`package-lock.json` あり）

記事の新規生成や Amazon 商品照合、IndexNow 送信などの保守用スクリプトでは、別途環境変数や Python（`gsc_weekly` 用の [`requirements-gsc.txt`](requirements-gsc.txt)）が必要になることがあります。詳細は [`.env.example`](.env.example) および各 `scripts/` を参照してください。

### 閲覧・ビルド用（記事データはリポジトリ同梱）

```bash
npm ci
npm run dev      # 開発サーバー（astro dev）
npm run build    # 静的サイトを dist/ に出力
npm run preview  # ビルド結果のプレビュー
```

`npm run build` の前処理（`prebuild`）では、環境変数 `INDEXNOW_KEY` が設定されている場合のみ IndexNow 用のキーファイルを `public/` に書き出します（未設定の場合はスキップ）。

### テスト

```bash
npm test
```

### 記事・賞データの更新（運用者向け）

`package.json` の `scripts` に、記事生成（`generate` / `generate:*`）、文学賞データ取得（`fetch:*`）、Amazon 情報の付与（`enrich:*`）などのコマンドが定義されています。手順の詳細は [`docs/ARTICLE_GENERATION_CHECKLIST.md`](docs/ARTICLE_GENERATION_CHECKLIST.md) を参照。

```bash
# 作家別（slug は英数字ベース、省略時は自動生成）
npm run generate -- "伊坂幸太郎" isaka-kotaro

# ジャンル別（--genre は generate:genre に組み込み済み）
npm run generate -- --genre "百合" yuri
npm run generate:genre -- "百合 小説 おすすめ" yuri

npm run fetch:akutagawa-prize
```

Amazon Creators API 利用時は `.env` に `AMAZON_CREDENTIAL_ID`、`AMAZON_CREDENTIAL_SECRET`、`AMAZON_PARTNER_TAG` などを設定する必要があります（[`src/lib/amazon.ts`](src/lib/amazon.ts)）。

## 使っている技術

| 区分 | 内容 |
|------|------|
| フレームワーク | [Astro](https://astro.build/) 5 |
| コンテンツ | [@astrojs/mdx](https://docs.astro.build/en/guides/integrations-guide/mdx/)、Astro Content Collections |
| 言語 | TypeScript |
| フィード | [@astrojs/rss](https://docs.astro.build/en/guides/rss/) |
| OG 画像 | [satori](https://github.com/vercel/satori)、[sharp](https://sharp.pixelplumbing.com/) |
| フォント | [@fontsource/noto-sans-jp](https://fontsource.org/fonts/noto-sans-jp)（サイト内では Google Fonts も参照） |
| その他（スクリプト） | cheerio、amazon-creator-api-sdk、@phukon/duckduckgo-search など |
| ホスティング | GitHub Pages（カスタムドメイン `first-books.tadeku.net`） |

## 作者

伊藤祥太（あとーす）

- Web: [https://atohs.me](https://atohs.me)
- X: [@atohsaaa](https://x.com/atohsaaa)