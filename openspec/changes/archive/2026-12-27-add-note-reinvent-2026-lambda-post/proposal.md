# Proposal

## Why

note に公開した「このケース、どのLambdaを使う？｜AWS re:Invent 2026参加レポート」（2026-12-24）をブログの記事一覧から辿れるようにしたい。これまで Qiita・Hatena Blog の記事は外部リンク記事として掲載してきたが、note の記事はまだ掲載していない。

## What Changes

- 外部リンク記事を 1 件追加する: `content/posts/2026-12-24-reinvent-2026-lambda-execution-model/index.md`
  - `externalUrl`: `https://note.com/kag_ta_ikeda/n/n8d9ca23a0b65`
  - タイトル・日付は note の記事に合わせる
- 外部プラットフォームを示すカテゴリとして `note` を新たに使い始める（既存の `Qiita` / `Hatena Blog` と同じ扱い）

## Capabilities

### New Capabilities

- `external-posts`: 外部プラットフォーム（Qiita・Hatena Blog・note）に公開した記事を、ブログの記事一覧に外部リンクとして掲載する振る舞い

### Modified Capabilities

（なし。`openspec/specs/` に既存の capability はない）

## Impact

- 追加: `content/posts/2026-12-24-reinvent-2026-lambda-execution-model/index.md`
- タクソノミー: カテゴリ `note`、タグ `AWS` / `Lambda` / `Serverless` / `AWS re:Invent` が新設され、それぞれのタクソノミーページが生成される
- テンプレート・設定・CSS の変更なし
