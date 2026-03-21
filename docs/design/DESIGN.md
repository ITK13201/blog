# ブログサイト設計書

## 概要

Hugo + Blowfish テーマを使ったブログサイト。
既存のポートフォリオサイトとは独立して運用し、ポートフォリオ側からリンクで参照される形をとる。

## 前提条件

- **既存ポートフォリオサイト**: 別途運用中。本ブログへのリンクを掲載する
- **ブログのみ実装**: About / Portfolio などのページは不要
- **Hugo バージョン**: extended 版を使用（Sass/SCSS 処理に必要）
- **テーマ**: [Blowfish](https://blowfish.page/) (Hugo Modules 経由でインストール)

---

## ディレクトリ構成

```
blog/
├── config/_default/
│   ├── hugo.toml          # サイト基本設定
│   ├── languages.ja.toml  # 言語・著者設定（日本語）
│   ├── menus.ja.toml      # ナビゲーションメニュー
│   ├── params.toml        # テーマパラメータ
│   ├── markup.toml        # HTML レンダラー設定
│   └── module.toml        # Hugo Modules 設定
├── content/
│   ├── _index.md          # トップページ（記事一覧）
│   └── posts/
│       ├── _index.md      # 記事一覧セクション
│       └── <slug>/
│           ├── index.md   # 記事本文
│           └── featured.jpg  # アイキャッチ画像（任意）
├── assets/
│   └── img/
│       └── avatar.jpg     # プロフィール画像
├── static/
└── go.mod / go.sum        # Hugo Modules 依存関係
```

---

## 設定方針

### `config/_default/hugo.toml`

| 項目 | 値 | 備考 |
|------|-----|------|
| `baseURL` | `https://blog.i-tk.dev/` | |
| `defaultContentLanguage` | `"ja"` | 日本語メイン |
| `languageCode` | `"ja"` | |
| `title` | `"ITK's Blog"` | |
| Outputs | HTML, RSS, JSON | JSON は検索機能に必要 |

### `config/_default/params.toml`（主要項目）

| 項目 | 値 | 備考 |
|------|-----|------|
| `colorScheme` | `"blowfish"` | |
| `homepage.layout` | `"page"` | トップを記事一覧にする |
| `article.showReadingTime` | `true` | 読了時間表示 |
| `article.showTableOfContents` | `true` | 目次表示 |
| `article.showTaxonomies` | `true` | タグ・カテゴリ表示 |
| `article.showDate` | `true` | 公開日表示 |
| `article.showPagination` | `true` | 前後ページネーション |
| `list.groupByYear` | `true` | 年別グループ表示 |

### `config/_default/menus.ja.toml`

ナビゲーションはシンプルに以下のみ：

- **記事一覧** (`/posts/`)
- **タグ** (`/tags/`)
- **Portfolio** (外部リンク → `https://www.i-tk.dev`)

---

## コンテンツ構成

### トップページ (`content/_index.md`)

記事一覧をトップに直接表示する。`homepage.layout = "page"` と組み合わせて、
最新記事が並ぶシンプルな構成にする。

### 記事 (`content/posts/<slug>/index.md`)

**フロントマター標準テンプレート:**

```yaml
---
title: "記事タイトル"
description: "記事の概要（OGP・一覧ページに使用）"
date: 2026-01-01
draft: false
tags:
  - タグ1
  - タグ2
showReadingTime: true
showTableOfContents: true
showTaxonomies: true
---
```

### タクソノミー

- **タグ** (`/tags/`): 記事のトピック分類に使用
- カテゴリは使わず、タグのみで管理（シンプルに保つ）

---

## 機能要件

| 機能 | 実装方針 |
|------|---------|
| 記事一覧 | Blowfish デフォルトのリスト表示 |
| タグ一覧 | `/tags/` ページ（自動生成） |
| RSS フィード | `/index.xml`（自動生成） |
| サイト内検索 | Blowfish 標準（Fuse.js 使用、JSON output が必要） |
| シンタックスハイライト | Hugo 標準（Chroma） |
| 数式 | KaTeX shortcode（必要になったら追加） |
| OGP メタデータ | Blowfish が自動生成 |
| サイトマップ | Hugo が自動生成 |
| コメント | 実装しない（シンプルに保つ） |
| アナリティクス | 必要になったら追加（Umami など） |

---

## デプロイ方針

| 項目 | 内容 |
|------|------|
| ホスティング | GitHub Pages または Cloudflare Pages |
| CI/CD | GitHub Actions（`hugo` コマンドでビルド） |
| カスタムドメイン | 任意（後から設定可能） |

---

## 実装ステップ

1. **Hugo プロジェクト初期化** — `hugo new site . --force`
2. **Blowfish テーマ導入** — Hugo Modules (`go mod init` + `module.toml`)
3. **設定ファイル作成** — `config/_default/` 配下の各 `.toml`
4. **コンテンツ作成** — `_index.md` とサンプル記事
5. **ローカル確認** — `hugo server -D`
6. **デプロイ設定** — GitHub Actions ワークフロー

---

## 決定事項

| 項目 | 値 |
|------|-----|
| サイト URL | `https://blog.i-tk.dev/` |
| ブログタイトル | `ITK's Blog` |
| カラースキーム | `blowfish` |
| 著者名 | `ITK` |
| ポートフォリオサイト URL | `https://www.i-tk.dev` |
