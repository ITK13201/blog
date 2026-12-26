# external-posts Specification

## Purpose

外部プラットフォーム（Qiita・Hatena Blog・note）に公開した記事を、ブログ内の記事一覧から元記事へ遷移できる外部リンク記事として掲載する。

## Requirements

### Requirement: note の re:Invent 2026 Lambda 記事を外部リンク記事として掲載する
ブログは note の記事「このケース、どのLambdaを使う？｜AWS re:Invent 2026参加レポート」を、公開日 2026-12-24 の外部リンク記事として掲載しなければならない (SHALL)。記事のリンク先は `https://note.com/kag_ta_ikeda/n/n8d9ca23a0b65` でなければならない (MUST)。

#### Scenario: 記事一覧に表示される
- **WHEN** 本番ビルドしたサイトの記事一覧を開く
- **THEN** 当該記事のタイトルが日付 2026-12-24 で表示される

#### Scenario: 元記事へ遷移する
- **WHEN** 記事一覧で当該記事のカードをクリックする
- **THEN** `https://note.com/kag_ta_ikeda/n/n8d9ca23a0b65` へ遷移する

### Requirement: 外部記事は公開元プラットフォームのカテゴリを持つ
外部リンク記事は、公開元プラットフォーム名のカテゴリ（`Qiita`・`Hatena Blog`・`note` のいずれか）と、内容の分類カテゴリ（例: `Tech`）を持たなければならない (SHALL)。

#### Scenario: note カテゴリから辿れる
- **WHEN** カテゴリ `note` のタクソノミーページを開く
- **THEN** 当該記事が一覧に含まれる

#### Scenario: Tech カテゴリにも含まれる
- **WHEN** カテゴリ `Tech` のタクソノミーページを開く
- **THEN** 当該記事が既存の Qiita・Hatena Blog の記事とともに一覧に含まれる
