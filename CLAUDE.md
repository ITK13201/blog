# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# ローカル開発サーバー（下書き含む）
hugo server -D

# 本番ビルド
hugo --minify

# ビルド確認（出力なしで検証）
hugo build
```

## Architecture

Hugo + [Blowfish v2](https://blowfish.page/) テーマのブログサイト。テーマは Hugo Modules 経由で管理（`go.mod`）。

### 設定構造

`config/_default/` 配下に分割して管理：

| ファイル | 役割 |
|---------|------|
| `hugo.toml` | baseURL・タクソノミー・outputs |
| `params.toml` | テーマパラメータ（カラー・レイアウト・Analytics） |
| `languages.ja.toml` | 著者情報・言語設定 |
| `menus.ja.toml` | ナビゲーションメニュー |
| `markup.toml` | Goldmark・Chroma 設定 |
| `module.toml` | Blowfish テーマの Hugo Modules インポート |

### コンテンツ

- 記事: `content/posts/<date>-<slug>/index.md`（日付プレフィックス必須）
- 外部リンク記事（Qiita・Hatena Blog）: フロントマターに `externalUrl` を設定
- デフォルト feature 画像: `assets/img/default-feature.png`
- 背景画像: `static/img/bg-light.png` / `static/img/bg-dark.png`

### 記事フロントマター

```yaml
title: ""
description: ""
date: 2026-01-01
draft: false
categories:
  - Tech
tags:
  - TagName
# 外部リンク記事の場合
externalUrl: "https://..."
```

### カスタマイズ

- **CSS**: `assets/css/custom.css`（スティッキーヘッダー・背景画像・半透明カード）
- **i18n**: `i18n/ja.yaml`（Blowfish の日本語 UI 文字列を英語で上書き）
- **feature 画像**: `featureimage` フロントマターには `assets/` 配下のパスを指定（`static/` は不可）

### デプロイ

Cloudflare Pages で自動デプロイ。設定値：
- Build command: `hugo --minify`
- Output directory: `public`
- 環境変数: `HUGO_VERSION=0.157.0`、`HUGO_ENV=production`

> `HUGO_ENV=production` を設定しないと Google Analytics タグが HTML に出力されない。
