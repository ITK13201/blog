# Tasks

## 1. 外部リンク記事の追加

- [x] 1.1 `content/posts/2026-12-24-reinvent-2026-lambda-execution-model/index.md` を作成し、既存の外部リンク記事と同じ形式のフロントマター（`title: "このケース、どのLambdaを使う？｜AWS re:Invent 2026参加レポート"`、`date: 2026-12-24`、`draft: false`、`externalUrl: "https://note.com/kag_ta_ikeda/n/n8d9ca23a0b65"`、`categories: [note, Tech]`、`tags: [AWS, Lambda, Serverless, AWS re:Invent]`、`showTaxonomies: true`）を書き、ファイル末尾に改行があることを確認する

## 2. 確認

- [x] 2.1 `hugo --minify` がエラーなく完了し、`public/index.html` または記事一覧ページに当該タイトルと note の URL が含まれることを `grep` で確認する
- [x] 2.2 `public/categories/note/` と `public/categories/tech/` が生成され、両方に当該記事が載っていることを確認する
