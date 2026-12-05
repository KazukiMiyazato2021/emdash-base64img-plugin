---
id: T35
title: "EmDash 1.7.0 に対応する(v0.2.0)"
type: 実装
status: done
wave: 8
depends_on:
  - "[[T34-release]]"
soft_depends_on: []
blocks: []
files:
  - "package.json・playground/package.json・package-lock.json"
  - "src/server/plugin.ts(PLUGIN_VERSION)・src/admin/parts/DropZone.tsx(コメント)"
  - "tests/admin/admin-css.test.ts・tests/admin/parts.test.tsx"
  - "e2e/support/admin.ts・e2e/*.spec.ts"
  - "README.md・plans/base64-image-plugin-spec.md・docs/emdash-admin-save-flow.md ほか"
spec:
  - "[[base64-image-plugin-spec#14. 配布とバージョン]]"
  - "[[base64-image-plugin-spec#18. 既知の制約とリスク]]"
tags:
  - task
  - emdash
created: 2026-12-05
---

# T35: EmDash 1.7.0 に対応する(v0.2.0)

## 目的

EmDash の最新の version(1.7.0、2026-12-01 公開)でプラグインを使えるようにする。v0.1.0 は 0.39.1 が対象で、peer が `^0.39.0` のため、1.x のサイトには入れられなかった。

## やったこと

- `emdash` / `@emdash-cms/admin` / `@emdash-cms/cloudflare` を 1.7.0、`@cloudflare/kumo` を 2.19.0、`zod` を `^4.6.7` にした。peer は `emdash` と `@emdash-cms/admin` が `^1.7.0`、`@cloudflare/kumo` が `2.19.0`。
- `package.json` の `version` と `PLUGIN_VERSION` を 0.2.0 にした。
- unit test 2 件と E2E 10 件を、1.7.0 の管理画面に合わせた。
- README・仕様書・知見ノートを直した。D1 のクエリ結果のサイズの上限(50 MB、2026-11-04 から)を仕様書 2.2 に足した。

## 結果

- プラグイン本体(`src/`)の動作の変更は要らなかった(変えたのは version の定数とコメントだけ)。
- `npm run verify`(build・lint・unit test)と `npm run test:e2e`(Chromium・Firefox・API)が通る。根拠: **実測のみ**
- 既存の投稿で、処理中に保存しても、あとから足した画像がフォームに残り、自動保存で保存されるようになった(EmDash 側の変更)。新規作成の最初の保存で widget が作り直されるのは同じ。
- 詳しくは [[emdash-admin-save-flow]]。

## 残っていること

- タグ `v0.2.0` を作って push する(README のインストールの手順は `#v0.2.0` を指している)。そのあと、GitHub の URL でのインストールを確かめる([[T34-1-publish-and-install-check|T34-1]] と同じ確認)。
- `wrangler dev` と D1 での動作([[T32-cloudflare-check|T32]])を、1.7.0 で確かめ直す。今回は Cloudflare 向けの build が通ることだけを確かめた。
- EmDash 1.0.0〜1.5.0 の CHANGELOG を読む。
- 仕様書と知見ノートの `references/emdash/` のパス・行番号は、0.39.1 のまま。
