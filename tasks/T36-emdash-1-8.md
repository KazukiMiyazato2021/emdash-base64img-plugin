---
id: T36
title: "EmDash 1.8.0 に対応する(v0.3.0)"
type: 実装
status: done
wave: 9
depends_on:
  - "[[T35-emdash-1-7]]"
soft_depends_on: []
blocks: []
files:
  - "package.json・playground/package.json・package-lock.json"
  - "src/server/plugin.ts(PLUGIN_VERSION・content:beforeSave の引数の型)"
  - "tests/admin/admin-css.test.ts・e2e/upload-target.spec.ts"
  - "README.md・playground/README.md・plans/base64-image-plugin-spec.md・docs/emdash-1-8-upgrade.md ほか"
spec:
  - "[[base64-image-plugin-spec#14. 配布とバージョン]]"
tags:
  - task
  - emdash
created: 2026-12-29
---

# T36: EmDash 1.8.0 に対応する(v0.3.0)

## 目的

EmDash 1.8.0(2026-12-14 公開)でプラグインを使えるようにする。v0.2.0 の peer(`^1.7.0`)は 1.8.0 を含むので入れられるが、`strict: false` のサイトの `tsc` が通らない。

## やったこと

- `emdash` / `@emdash-cms/admin` / `@emdash-cms/cloudflare` を 1.8.0 にした。peer は `emdash` と `@emdash-cms/admin` が `^1.8.0`。`@cloudflare/kumo` と `zod` は変えていない。
- `content:beforeSave` の handler に、引数の型を書いた(実行時の動作は同じ)。
- `package.json` の `version` と `PLUGIN_VERSION` を 0.3.0 にした。
- unit test 1 件の例のクラスを替え、E2E 1 件で、管理画面の起動が終わるのを待つようにした。
- README・仕様書・知見ノートを直した。

## 結果

- 型検査・lint・build・unit test(1,870 件)・E2E(151 件成功、1 件 skip)が通る。根拠: **実測のみ**
- `wrangler dev` とローカルの D1 で、アップロード・投稿の公開・サイトの表示・保存の拒否が動く。根拠: **実測のみ**
- 詳しくは [[emdash-1-8-upgrade]]。

## 残っていること

- マージのあと、タグ `v0.3.0` を作って push する(README のインストールの手順は `#v0.3.0` を指している)。そのあと、GitHub の URL でのインストールを確かめる([[T34-1-publish-and-install-check|T34-1]] と同じ確認)。
- `e2e/fixtures/make-images.ts` は、macOS 15 では AVIF を作れずに止まる([[emdash-1-8-upgrade#E2E の入力画像(macOS 15)]])。
