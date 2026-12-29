---
title: EmDash 1.8.0 で変わったこと(hook の型・ctx.content.delete・開発用のルート)
aliases:
  - EmDash 1.8.0 への対応
  - emdash 1.8 upgrade
tags:
  - docs
  - emdash
source_task: "[[T36-emdash-1-8]]"
created: 2026-12-29
updated: 2026-12-29
---

# EmDash 1.8.0 で変わったこと(hook の型・ctx.content.delete・開発用のルート)

> [!summary] 要点
> - EmDash を 1.7.0 から 1.8.0 に上げた([[T36-emdash-1-8|T36]])。プラグイン本体(`src/`)の実行時の動作の変更は要らなかった。
> - **hook の event の型が、`strict: false` の利用者の設定では、すべてのプロパティが省略可になる。** v0.2.0 のまま 1.8.0 のサイトに入れると、その設定の `tsc` が `src/server/plugin.ts` で TS2345 になる。`content:beforeSave` の引数の型を書いて直した。根拠: **実測のみ**
> - `@cloudflare/kumo`(2.19.0)と `zod`(4.6.7)は、1.7.0 と同じ版のまま。
> - 関連: [[emdash-admin-save-flow]](1.7.0 で変わったこと)、[[emdash-dependency-versions]]、[[git-dependency-ts-source]]

## 確かめた結果

| 確認 | 結果 | 根拠レベル |
|---|---|---|
| 型検査(3 つの設定)・lint・build(Node 向けと Cloudflare 向け) | 成功(型は 1 か所直した) | 実測のみ |
| unit test | 1,870 件成功(1 件の例を直した) | 実測のみ |
| E2E(Chromium・Firefox・API) | 151 件成功、1 件 skip(1 件の待ち方を直した) | 実測のみ |
| `wrangler dev`(ローカルの D1) | サンプルの投稿の作成(アップロードと公開)、`/posts/` の表示、知らない画像 ID の保存の拒否(`SAVE_REJECTED`)が動いた。管理画面の操作・クエリ数は確かめていない | 実測のみ |

E2E で直したのは `e2e/upload-target.spec.ts` のダッシュボードのテスト。管理画面の起動の途中で読み込み直すと、1.8.0 は `failed to boot admin interface` を console に出す。遅いマシンの Firefox で起きたので、起動が終わるのを待ってから次に進むようにした。

## hook の event の型

- 1.8.0 の `ContentHookEvent` は、手書きの interface ではなく、hook の宣言から導いた型(`HookEvent<"content:beforeSave">`)になった(`node_modules/emdash/dist/types-*.d.mts`)。
- `strict: true` では、`content`・`collection`・`isNew` は今までどおり必須。`strict: false`(`tsconfig.consumer-loose.json`)では、すべて省略可になり、必須のプロパティを持つ `ImageEntryHookEvent` に渡せない。根拠: **実測のみ**
- 直し方: `handler: async (event: ImageEntryHookEvent, ctx) => …` と、引数の型を書く。どちらの設定でも、型の変換(`as`)なしで通る。
- ほかの hook(`imageOwnerHooks`・`imageDeletedHooks`)は、はじめから引数の型を書いているので、そのまま通る。

## リリースノートで見た点

`emdash`・`@emdash-cms/admin` の 1.7.1 と 1.8.0、`@emdash-cms/cloudflare` の 1.8.0 のリリースノートを読んだ。このプラグインに関わりうるものだけを書く。

| 変更 | このプラグインへの影響 | 根拠レベル |
|---|---|---|
| content の hook の event の `byline` / `bylines` に `bylines:read` が要る | なし(読んでいない) | 実測のみ(`src/` の検索) |
| hook が受け付けない戻り値は捨てられる | なし(どの hook も値を返さない) | 公式ドキュメントのみ |
| slug だけの保存でも、`content` が空の `content:beforeSave` が呼ばれる | なし(`validateReferencesBeforeSave` は空の `content` で何もしない。`b64_images` の更新は `image` が無ければ通す) | 公式ドキュメントのみ |
| `ctx.content.delete` が `content:beforeDelete` の hook を呼び、止められると `DELETE_BLOCKED` で失敗する | ほかのプラグインが `b64_images` の削除を止めると、画像管理ページの「ゴミ箱に移す」は失敗する(画像は残る)。アップロードの後始末は、例外をログに出して続ける | 公式ドキュメントのみ(実際には試していない) |
| `ctx.content.create` の `data` は、コレクションのフィールドと `seo` だけを受け付ける | なし(`image` だけを渡している) | 実測のみ(E2E) |
| ルートの body の上限を、実際に届いたバイト数で数える | なし(宣言した `maxBytes` は今までどおり) | 公式ドキュメントのみ |
| `/_emdash/` の応答に `frame-ancestors 'none'` が付く | なし(iframe で開いていない) | 公式ドキュメントのみ |
| 開発用のルート(`setup/dev-bypass` など)は、ビルドしたサイトに入らない | 開発用ログインが使えるのは、今までどおり開発サーバーだけ。ビルドしたサイトでの応答は 403 から 404 になった | 実測のみ(`wrangler dev`) |
| セッションの cookie が、本番のビルドで `__Host-astro-session` になる | なし(cookie の名前を使っていない)。サイトの CDN や WAF の規則が名前で判定していれば、サイト側で直す | 実測のみ(`src/`・`e2e/` の検索) |

## ロックファイルの上げ方

- `package.json` の版を書き換えて `npm install` すると、`ERESOLVE` で止まる。`@emdash-cms/cloudflare` の peer が `emdash` の同じ版だけ(`"1.7.0"`)で、ロックに残った 1.7.0 と 1.8.0 の `emdash` がぶつかるため。
- `--force` や `--legacy-peer-deps` は使わず、`package-lock.json` から `node_modules/emdash` と `node_modules/@emdash-cms/*`(その下の入れ子も)の項目だけを消し、`node_modules` の同じディレクトリも消してから `npm install` した。版が変わったのは EmDash のパッケージだけだった(新しく入ったのは `@emdash-cms/internal-utils` 0.1.0)。根拠: **実測のみ**

## 管理画面の CSS

- `w-1/2` が管理画面の CSS に入った。`tests/admin/admin-css.test.ts` は「無いクラス」の例に使っていたので、例を `w-3/7` に替えた。部品が使うクラスは、すべて 1.8.0 の CSS にもある。根拠: **実測のみ**

## E2E の入力画像(macOS 15)

- macOS 15.8.4 の `sips` は AVIF を書けず(`Can't write format: public.avif`)、`e2e/fixtures/make-images.ts` が止まる。macOS 26.4 では書けた。根拠: **実測のみ**
- 今回は、`avif-640x480.avif` だけを `avifenc`(libavif)で作り、`e2e/fixtures/images/` に置いてから E2E を実行した。`make-images.ts` は変えていない。
