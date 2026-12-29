---
title: EmDash Base64 画像プラグイン 仕様書
aliases:
  - base64-image プラグイン仕様
  - emdash-plugin-base64-image
tags:
  - emdash
  - plugin
  - spec
  - webp
status: 実装済み(v0.3.0)
created: 2026-09-23
updated: 2026-12-29
emdash-version: 1.8.0
plugin-id: base64-image
package: emdash-plugin-base64-image
---

# EmDash Base64 画像プラグイン 仕様書

> [!summary] 概要
> R2 などのオブジェクトストレージを使わずに、EmDash で画像を扱うための native プラグイン。
> - 管理画面でアップロードした画像を、ブラウザで WebP に圧縮する(保存する data URL で 100,000 バイト以下)。
> - base64 の data URL を、D1 に JSON として保存する。
> - width / height を保持し、サイト側では `<img width height>` で描画して Layout Shift を抑える。

> [!info] 根拠レベルと参照パス
> - 事実には根拠レベルを付ける: **実測+公式ドキュメント** / **実測のみ** / **公式ドキュメントのみ** / **外部ドキュメントのみ** / **推測のみ**
> - EmDash のソースコードを読んで確認した事実(実行はしていない)は「公式ドキュメントのみ」に含める。
> - ファイルパスは、特に断りがなければ `references/emdash/` 以下を指す(EmDash 0.39.1 時点。タグ `emdash@0.39.1`)。2026-09-23 に書いた時点では、0.38.0 のあとの未リリースの開発版(`ea275faf`)を読んでいた。0.39.1 との差で行がずれた箇所は直した([[T01-2-emdash-0-39|T01-2]])。

## 目次

- [[#1. 背景と目的]]
- [[#2. 動作環境と制約]]
- [[#3. スコープ]]
- [[#4. アーキテクチャ]]
- [[#5. データモデル]]
- [[#6. 圧縮仕様(ブラウザ)]]
- [[#7. アップロード(書き込み経路)]]
- [[#8. サーバー側の検証]]
- [[#9. 参照元の記録と未使用画像の検出]]
- [[#10. 画像のライフサイクル]]
- [[#11. 管理画面 UI]]
- [[#12. サイト側の描画]]
- [[#13. 設定]]
- [[#14. 配布とバージョン]]
- [[#15. リポジトリ構成・ツール・テスト]]
- [[#16. 実装前の検証(スパイク)]]
- [[#17. 実装時に再確認する事項]]
- [[#18. 既知の制約とリスク]]
- [[#19. 対象外・将来の検討事項]]
- [[#20. 決定ログ]]
- [[#付録 A. 実測データ]]
- [[#付録 B. 参考資料]]

## 用語

| 用語 | 意味 |
|---|---|
| 画像エントリ | 非表示コレクション `b64_images` の1エントリ。画像1枚の本体(data URL)を持つ |
| 参照 | 投稿などのフィールドに保存する値。画像エントリの ID・寸法・alt だけを持つ |
| 参照元 | ある画像を参照しているエントリとフィールド(`collection` / `entryId` / `locale` / `field`) |
| 未使用画像 | 現在のコンテンツ(公開版・下書き)のどこからも参照されていない画像エントリ |

---

## 1. 背景と目的

**目的**
- 画像を base64 で DB に保存できる EmDash プラグインを作る。
- 保存形式は JSON だが、管理画面では画像として表示する。
- アップロード時に WebP に圧縮し、サイズを小さくする。
- 画像の width / height も保存し、表示時の Layout Shift を減らす。

**動機(Q1)**
- R2 を使わずに EmDash を動かしたい。
- R2 を使うには、Workers Paid プランは不要だが、「R2 サブスクリプションのチェックアウト(支払い情報の登録)」が必要になる。無料枠(10GB-month/月)内であれば請求は $0。
  - 根拠: 公式ドキュメントのみ(Cloudflare R2 Get started / Pricing)
- このプラグインは「支払い情報を登録せずに運用する」ことを前提とする。

## 2. 動作環境と制約

### 2.1 想定する環境

- Cloudflare Workers Free + D1 Free。storage(R2)は使わない。
- EmDash 1.8.0(v0.3.0 から。2026-12-29、[[T36-emdash-1-8|T36]])。v0.2.0 は 1.7.0([[T35-emdash-1-7|T35]])、v0.1.0 は 0.39.1 が対象(1.0 前のため、マイナーバージョンでも破壊的変更がありえた)。
  - この仕様書の `references/emdash/` のファイルパスと行番号、「0.39.1 では」と書いた EmDash の内部の説明は、0.39.1 のときに読んだもの。1.7.0 では、型検査・unit test・E2E が通ることで確かめていて、ソースは読み直していない。1.7.0 で変わった点は [[emdash-admin-save-flow]]、1.8.0 で変わった点は [[emdash-1-8-upgrade]] にまとめた。
  - 最初は 0.38.0 を想定していた。npm の 0.38.0 には、このプラグインが使う capability(`schema:read` / `content:publish` / `content:revisions:read`)が無い(実測)。そのため、それらが入った 0.39.x を対象にした(2026-09-24、利用者の判断。[[T01-2-emdash-0-39|T01-2]])。
- 管理画面を操作するブラウザは Chrome / Edge / Firefox。**Safari は対象外。**

### 2.2 プラットフォームの上限

| 項目 | 値 | 根拠 |
|---|---|---|
| Workers Free のリクエスト数 | 100,000 / 日 | 公式ドキュメントのみ |
| Workers Free の CPU 時間 | 10ms / リクエスト | 公式ドキュメントのみ |
| Workers のメモリ | 128MB | 公式ドキュメントのみ |
| Workers のサイズ | 圧縮前 64 MiB(Free・Paid とも。2026-09-04 に圧縮後の上限(Free 3 MB)は無くなった)。playground の Worker は圧縮前 13,158 KiB(gzip で約 3,358 KiB)で収まる([[T32-cloudflare-check\|T32]]) | 実測+公式ドキュメント |
| Workers の起動時間 | 1 秒(グローバルスコープの評価)。playground では測っていない(デプロイが要る。[[T32-cloudflare-check\|T32]]) | 公式ドキュメントのみ |
| Workers Free のサブリクエスト | 外部(fetch)は 50 / 呼び出し、Cloudflare のサービス(D1 など)は 1,000 / 呼び出し。D1 のクエリは後者に入る([[cloudflare-workers-free-d1-limits]]) | 公式ドキュメントのみ |
| D1 の 1 日の行の読み書き(Free) | 読み 500 万行 / 日、書き 10 万行 / 日。2026-09-01 からは、超えると UTC の 0 時までクエリが失敗する | 公式ドキュメントのみ |
| D1 の DB サイズ(Free) | 500MB / DB、5GB / アカウント | 公式ドキュメントのみ |
| D1 の1行・1値のサイズ | 2MB | 公式ドキュメントのみ |
| D1 のクエリ結果のサイズ | 50MB(2026-11-04 から。超えるとクエリが失敗する)。このプラグインの 1 クエリは、最大の設定でも約 25MB(サイトの描画: 50 件 × 500,000 バイト)。標準の `b64_images` の一覧(1 ページ 100 件)は、最大の設定だと超えうる | 公式ドキュメントのみ(1 クエリの量は推測のみ) |
| D1 の SQL 文の長さ | 100KB | 公式ドキュメントのみ |
| D1 のバインド変数 | 100 / クエリ | 公式ドキュメントのみ |
| D1 Time Travel(Free) | 7日 | 公式ドキュメントのみ |
| EmDash の標準 API のリクエスト body | 10MB(`packages/core/src/api/parse.ts:13`)。プラグインのルートには当てはまらない | 公式ドキュメントのみ |
| プラグインのルートのリクエスト body | `request` を宣言したルートだけ、既定 1 MiB・最大 8 MiB(`maxBytes`)。宣言しないと上限なし([[emdash-plugin-route-body-limit]]) | 実測+公式ドキュメント |

### 2.3 storage なしで使えなくなる EmDash の機能

- メディアライブラリへのアップロード。標準の `image` / `file` フィールドや、リッチテキストへの画像アップロードも含む。いずれも `NO_STORAGE` エラーになる(`packages/core/src/astro/routes/api/media.ts:124` ほか)。
- 自動バックアップ(`STORAGE_NOT_CONFIGURED`)。
- 結果として、**このプラグインがサイトで唯一の画像の手段**になる。
- 根拠: 公式ドキュメントのみ

> [!note] 「storage を指定しない」と「storage が無い」は違う(2026-09-24 に確認)
> - EmDash 0.39.1 は、`storage` を省略すると `./.emdash/uploads` の local storage を既定にする(`packages/core/src/astro/integration/index.ts:71-75`、`:335` の `config.storage ?? DEFAULT_STORAGE`)。根拠: 公式ドキュメントのみ
> - Node(playground)では、省略したままでも標準のメディアのアップロードが成功した。`NO_STORAGE` になったのは、型定義に無い `storage: false` を渡したときだけ。根拠: 実測+公式ドキュメント([[T02-playground#結果|T02]])
> - workerd(`wrangler dev`)では、省略したときの local storage の `mkdir` が `EPERM` で失敗し、標準のメディアのアップロードは 500 `UPLOAD_ERROR`(`Upload failed`)になった。`NO_STORAGE` にはならないが、上の機能が使えなくなることに変わりはない。根拠: 実測+公式ドキュメント(`packages/core/src/storage/local.ts:80`・`:107`、`packages/core/src/astro/routes/api/media.ts:285`。本番の Workers は未確認。[[T32-cloudflare-check|T32]]、[[T02-1-prettier-storage-capacity|T02-1]])

### 2.4 バックアップ

> [!warning] 復旧手段は D1 Time Travel(直近7日)のみ
> - `wrangler d1 export` は仮想テーブルを含む DB では使えない(公式ドキュメントのみ: Cloudflare D1 Import/Export)。
>   - EmDash の検索機能は FTS5 の仮想テーブルを使う(`packages/core/src/search/fts-manager.ts:111`)。
>   - Cloudflare テンプレートは検索が既定で有効(`templates/blog-cloudflare/seed/seed.json:18`)。
>   - つまり、このプラグインと関係なく SQL ダンプが取れない。
> - 検索を無効にしても、base64 を含む行は SQL 文の 100KB 上限を超える。そのため、ダンプからの復元は失敗する見込み(公式ドキュメントのみ: limits と import のトラブルシュートからの推論、未実測)。
> - 7日より前に戻す必要が出てきたら、プラグインとは別に独自のエクスポート/リストアツールで対応する。

## 3. スコープ

| # | 用途 | 扱い | 理由 |
|---|---|---|---|
| 1 | 専用の画像フィールド(1フィールドに1枚) | **対象** | — |
| 2 | ギャラリー(1フィールドに複数枚) | **対象** | — |
| 3 | リッチテキスト本文中の画像 | 対象外 | 本文ブロックの編集 UI は Block Kit 要素しか使えず、ファイル選択や圧縮の UI を入れられない(`packages/admin/src/components/editor/PluginBlockNode.tsx:41`)。公式ドキュメントのみ |
| 4 | OGP / X カード画像 | 対象外(将来検討) | SNS のクローラーは HTTP(S) の URL が前提と思われる(推測のみ)。対応するには画像を返す公開ルートが必要 |

## 4. アーキテクチャ

### 4.1 構成要素

| 要素 | 役割 |
|---|---|
| native プラグイン `base64-image` | React の field widget、画像管理ページ、一覧の列、アップロード用ルート、保存 hook |
| 非表示コレクション `b64_images` | 画像本体の置き場所(1エントリ1画像) |
| 投稿側の `json` フィールド | 画像への**参照だけ**を持つ |
| プラグインストレージ `imageRefs` | 参照元・サムネイル・サイズなどのメタデータ(base64 本体は持たない) |

**native プラグインにする理由**
- sandboxed プラグインの field widget で使えるのは、Block Kit 要素(`text_input` / `number_input` / `toggle` / `select` / `media_picker`)だけ。ファイル選択、canvas での圧縮、プレビューができない。
- 根拠: `skills/creating-plugins/references/admin-ui.md`、`packages/admin/src/components/ContentEditor.tsx:1806`(公式ドキュメントのみ)

**プラグインの定義**([[T29-plugin-definition|T29]])
- `definePlugin` は `src/server/plugin.ts` の `createBase64ImagePlugin()` にまとめる。`src/index.ts` は `createPlugin()` と descriptor の `base64ImagePlugin()` だけを持つ。
- `content:beforeSave` は 1 つのプラグインに 1 つだけなので、`b64_images`([[#8. サーバー側の検証|8 章]]②)とほかのコレクション(③)を 1 つの handler で振り分ける。priority は 200(EmDash の既定の 100 より後。ほかのプラグインの beforeSave が値を変えたあとの、実際に保存される値を確かめる)、`errorPolicy` は既定の `abort`(`continue` にすると拒否の例外が捨てられ、保存が通る)。根拠: 実測+公式ドキュメント([[emdash-plugin-definition-registration]])

**画像本体を投稿に直接持たせない理由(Q4)**
- 管理画面の一覧は、1ページ100件を全データ込み(`SELECT *`)で取得する(`packages/admin/src/router.tsx:440`、`packages/core/src/database/repositories/content.ts:760`)。
  - カバー1枚+10枚ギャラリーの投稿が100件あると、応答は 146.9MB になり、Workers のメモリ上限 128MB を超える。
  - 根拠: 実測+公式ドキュメント([[#付録 A. 実測データ|付録 A.1]])
- リビジョンは、保存のたびに全データを複製し、最大50件残す(`packages/core/src/cleanup.ts:37`)。

**画像本体をプラグインストレージに置かない理由**
- サイト側のテンプレートからプラグインストレージを読む公開 API がない。`createPluginStorageAccessor` は `index.ts` から export されていない(`packages/core/src/database/repositories/plugin-storage.ts:539`)。
- 根拠: 公式ドキュメントのみ

### 4.2 アップロードの流れ

```mermaid
sequenceDiagram
    autonumber
    actor Editor as 編集者
    participant W as widget(ブラウザ)
    participant R as アップロード用ルート
    participant C as b64_images
    participant S as imageRefs
    participant P as 投稿の保存処理
    Editor->>W: 画像を選択 / ドロップ / 貼り付け
    W->>W: デコード・リサイズ・WebP 圧縮<br/>サムネイル生成
    W->>R: POST(data URL・サムネイル・寸法・保存先)
    R->>R: 検証(保存先のフィールドとロケール・形式・サイズ・寸法)
    R->>C: create
    R->>S: メタデータを保存(参照元がわかれば記録)
    R->>C: getVersioned → publish
    R-->>W: 参照 { v, id, locale, width, height }
    W->>P: onChange(参照)→ 編集者が保存
    P->>P: beforeSave で参照を検証
    P-->>S: afterSave で参照元を追記
```

### 4.3 描画の流れ

```mermaid
flowchart LR
    A["Astro ページ"] --> B["getEmDashCollection / getEmDashEntry で投稿を取得"]
    B --> C["表示する参照を集める"]
    C --> D["resolveBase64Images"]
    D --> E["b64_images を ID の IN 句でまとめて取得"]
    E --> F["emdash/ui の Image で描画<br/>img に data URL と width・height"]
```

## 5. データモデル

### 5.1 画像エントリ(`b64_images`)

- コレクション設定: `hidden: true` / `routable: false` / `supports: []`(リビジョン・下書き・検索なし)
- フィールド: `image`(`json`、必須)

```jsonc
{
  "src": "data:image/webp;base64,UklGR…",  // 既定で 100,000 バイト以下
  "mimeType": "image/webp",
  "width": 1280,
  "height": 853,
  "filename": "IMG_0001.jpg",              // 元のファイル名(任意)
  "meta": { "v": 1, "bytes": 74668, "quality": 0.77 }  // スキーマのバージョン・WebP 本体のバイト数・圧縮時の画質(任意)
}
```

- `MediaValue` 互換の形。読み出すときにエントリ ID を `id` に入れ、参照の `alt` を加えると `MediaValue` に代入できる。`alt` は使う場所ごとに変えられるよう参照側で持つので、画像エントリには持たせない(Q3 + Q9)。
- `id` は値に持たせない。プラグインの `ctx.content.create` は ID を指定できず(`packages/core/src/emdash-runtime.ts:2135`)、新規作成時の `content:beforeSave` にも ID が渡らない(`:3339`)ため、作成が終わるまで ID が決まらない。根拠: 公式ドキュメントのみ([[T03-shared-contracts#結果|T03]])
- `meta.quality` は、ブラウザが申告した圧縮時の画質。保存済みの画像を開いたときに widget で画質を表示するために持つ([[#11. 管理画面 UI|11.2]])。サーバーは確かめない。
- `meta.bytes` は、保存 hook([[#8. サーバー側の検証|8 章]]の②)が、`src` をデコードした WebP 本体のバイト数と一致することを確かめる([[T11-server-validation#結果|T11]])。
- 作成時のロケールは、サイトの既定ロケールにする(`ctx.content.create` の既定値。`packages/core/src/plugins/types.ts:476`)。
- 画像エントリは、作成したあと変更しない。`image` を送る更新は、保存 hook([[#8. サーバー側の検証|8 章]]の②)が値によらず拒否する。`supports: []` のコレクションの更新は、公開中の値をそのまま書き換え、参照の寸法や `imageRefs` のサムネイルと食い違うため。根拠: 実測+公式ドキュメント([[T19-image-entry-hook#結果|T19]])

### 5.2 参照(投稿側フィールドの値)

```jsonc
// base64-image:image(単一)
{ "v": 1, "id": "01J…", "locale": "ja", "width": 1280, "height": 853, "alt": "説明文" }

// base64-image:gallery(複数)→ 上の参照の配列
[ { "v": 1, "id": "01J…", … }, { "v": 1, "id": "01J…", … } ]
```

- `id`: 画像エントリの ID。英数字で始まり、英数字・`_`・`-` だけからなる 128 文字まで(EmDash が作る ULID は満たす)。seed で slug を省いたエントリは seed の `id` がそのまま ID になるので(`packages/core/src/seed/apply.ts:676`)、`b64_images` を seed で作るときはこの規則に合わせる([[T03-shared-contracts#結果|T03]])。ただし、seed で作った画像を参照する投稿は、管理画面で保存できない([[#8. サーバー側の検証|8 章]]③)。画像はアップロードで作る。
- `locale`: 画像エントリのロケール。
  - 多言語サイトで取得時に locale を省くと、匿名の閲覧者には既定のロケールが、編集モードとプレビューの編集者にはページのロケールが使われる。見る人によって結果が変わるので、取得時にこの値を明示的に指定する(`packages/core/src/query.ts:769`)。根拠: 実測+公式ドキュメント([[T09-spike-query-count#結果|T09]])
- `alt`: 使う場所やロケールごとに設定できる。1,000 文字以内(Unicode のコードポイントで数える)。空欄は装飾画像として扱う。
- 型: `json` フィールドは、サイト側の型生成で `unknown` になる(`packages/core/src/schema/zod-generator.ts:499`)。プラグインから型定義と type guard を export する。

### 5.3 参照元メタデータ(プラグインストレージ `imageRefs`、キーは画像 ID)

```jsonc
{
  "owners": [
    { "collection": "posts", "entryId": "01J…", "locale": "ja", "field": "cover" }
  ],
  "bytes": 74668,
  "width": 1280,
  "height": 853,
  "thumb": "data:image/webp;base64,…",  // 長辺 96px 以下、data URL の長さで 8,000 バイト以下(WebP 本体で 5,982 バイト以下)
  "createdAt": "2026-09-23T12:00:00.000Z",
  "createdBy": "<userId>"
}
```

- インデックス: `createdAt`
- `owners` には追記だけを行い、保存時に削除はしない([[#9. 参照元の記録と未使用画像の検出]])。4 つのキーがすべて同じ参照元は重複させない。
- 参照元の記録(afterSave / afterPublish)は記録を作らない(記録を作るのはアップロード用ルート)。既存の記録を書き換えるときは、版(`revision`)を確かめて書く(`compareAndSet`)。無条件の `put` / `putMany` で書き直すと、その間に足された参照元が消える([[emdash-plugin-storage-conditional-writes]])。

### 5.4 容量の目安

- 画像1枚は最大 100,000 バイト。ただし、公開するとデータを丸ごと複製したリビジョンが 1 件できる(`packages/core/src/database/repositories/content.ts:2309-2318`。`supports: []` でも同じ。実測+公式ドキュメント、[[T02-playground#結果|T02]])。そのため 1 枚で DB を約 2 倍使い、D1 の 500MB で約 2,500 枚(未使用画像を含む。推測のみ)。
  - プラグインからは避けられない([[T18-upload-route#結果|T18]])。作成で公開状態にはできず(`ContentCreateOptions` は `locale` と `translationOf` だけ)、初めての公開は必ずその時点の値を複製する。小さい仮の値で公開してから差し替えると複製は 166 バイトになるが、標準 API でそのリビジョンを復元すると画像が仮の値に戻り、差し替え(`ctx.content.update`)は保存 hook を通らないので採らない。根拠: 実測+公式ドキュメント([[emdash-plugin-upload-route#公開時のリビジョンの複製を避けられるか]])
  - ゴミ箱に移す → 戻す → 公開し直す、を繰り返すと、そのたびに本体を写したリビジョンが 1 件増える(戻した画像は下書きになり、公開し直すと、前の公開のリビジョンも残る)。プラグインからは消せないので、上の見積もりに入っていない。根拠: 実測(件数)、推測のみ(大きさ)([[T21-2-list-publish-status#公開し直す操作の材料(T25 向け)|T21-2]])
- 投稿側の行とリビジョンには参照しか入らないため、小さいまま保たれる。

## 6. 圧縮仕様(ブラウザ)

### 6.1 エンコード方式

- canvas の `toBlob("image/webp", quality)` を使う。
  - 対応ブラウザ: Chrome 50 以降 / Edge 79 以降 / Firefox 96 以降(外部ドキュメントのみ: caniuse)
- 生成された Blob の `type` が `image/webp` でなければ、「このブラウザは非対応です」と表示して中断する。
  - Safari はデスクトップ・iOS とも 27.2 時点で未対応。エラーを出さずに PNG を返してしまう(外部ドキュメントのみ: caniuse)。

> [!note] WASM エンコーダーを使わない理由
> - 管理画面の本番 CSP は `script-src 'self' 'unsafe-inline'` で、`'wasm-unsafe-eval'` を含まない。そのため WASM は禁止されている(`packages/core/src/astro/middleware/csp.ts:92`、MDN)。
> - この CSP は本番で無条件に設定され、サイト側から上書きできない(`packages/core/src/astro/middleware/auth.ts:301`, `:322`)。
> - 開発モードでは CSP が付かない。WASM を使うと「開発では動くのに本番で壊れる」ことになる。

### 6.2 サイズ予算(Q6)

- `src`(先頭の `data:image/webp;base64,` を含む data URL 全体)の長さを `maxStoredBytes` 以下にする。既定は 100,000。
- WebP 本体に換算すると 74,982 バイト以下になる。計算式は `23 + 4 × ceil(B / 3) ≤ 100,000`。

### 6.3 リサイズと画質の方針(Q7)

1. EXIF の向きを反映してデコードする(`createImageBitmap(file, { imageOrientation: "from-image" })`)。
2. 長辺を `maxEdge`(既定 1600px)以下に縮小する。拡大はしない。
   - 縮小は `createImageBitmap(bitmap, { resizeWidth, resizeHeight, resizeQuality: "high" })` で行い、同じ大きさの canvas に 1:1 で描いてからエンコードする。Firefox 155 は `imageSmoothingQuality` を持たず、`drawImage` で 2 倍以上縮小するとエイリアシングが出て、同じ画質で 10〜25% 大きくなるため。この方法なら、Firefox は ImageMagick の Lanczos とほぼ同じ画素になる(PSNR 55〜59 dB)。根拠: 実測のみ([[T05-spike-canvas-webp#結果|T05]])
3. 画質 `minQuality`(既定 0.60)〜 0.92 の範囲で探索し、予算内に収まる最高の画質を採用する。
   - 順番は、`minQuality` を最初に試し、次に 0.92、そのあと 0.01 刻みの二分探索にする。収まらない長辺ではエンコードが 1 回で済み、5 枚で 1 枚あたり 2〜10 回、0.13〜0.51 秒だった(Apple M5 Pro)。根拠: 実測のみ([[T05-spike-canvas-webp#結果|T05]])
   - 画質は必ず範囲内の値を明示して渡す。省略や範囲外はブラウザの既定値(Chromium 0.80、Firefox 0.92)になり、Firefox は 0.995 以上で可逆になる。根拠: 実測+公式ドキュメント(同上)
4. `minQuality` でも収まらなければ、0.8 倍に縮小して手順 3 に戻る。長辺は四捨五入する(既定なら 1600 → 1280 → 1024 → 819 → 655 → 524px。[[T13-encode-search#結果|T13]])。
5. 長辺が `minEdge`(既定 480px)を下回ったら、エラーにする。
   - 元の長辺が `minEdge` より短い画像は、元の大きさで手順 3 を 1 回だけ行う(縮小はしない。収まらなければエラー)([[T13-encode-search#結果|T13]])。

既定値は、ブラウザでの測定(T05)のあとも変えない。この縮小方法なら、Chromium 153・Firefox 155 のどちらでも、5 枚すべてが 1024px 以上・画質 0.60 以上に収まった。ブラウザと cwebp の差は数ポイントで、Q7 の判断を変えるほどではない(実測のみ。[[#A.5 ブラウザの canvas での確認|付録 A.5]])。

写真5枚での結果(cwebp での見積もり。[[#付録 A. 実測データ|付録 A.2]]):

| 写真 | 採用される長辺 / 画質 |
|---|---|
| p1 | 1280px / 77 |
| p2 | 1600px / 80 |
| p3(細部が多い) | 1024px / 60 |
| p4 | 1024px / 77 |
| p5(単純) | 1600px / 92 |

### 6.4 サムネイル

- 本体と同時に、長辺 96px 程度の WebP を、data URL の長さで 8,000 バイト以下(WebP 本体で 5,982 バイト以下)で作る。アップロード時に一緒に送り、`imageRefs.thumb` に保存する。
  - 画質は本体の既定と同じ 0.60〜0.92 の範囲で、6.3 と同じ順に探し、収まる最高の画質にする。96px より小さい画像は拡大しない。96px の画質 0.60 でも収まらなければ 0.8 倍ずつ縮め、長辺が 48px を下回ったらエラー(`THUMB_OVER_BUDGET`)にする([[T13-encode-search#結果|T13]])。
  - サーバーは、長辺が 96px 以下の静止画の WebP だけを受け付ける(超えると `THUMB_DATA_INVALID`)。一覧に最大 100 枚並ぶので、小さなデータで大きな寸法を持つ画像を入れさせないため([[T11-server-validation#結果|T11]])。
- 用途: コンテンツ一覧の列と、画像管理ページ。

### 6.5 入力形式と上限(Q8)

| 区分 | 形式 | 扱い |
|---|---|---|
| 受け付ける | JPEG / PNG / WebP / AVIF / BMP | そのまま変換する |
| 受け付ける | GIF | 最初のフレームだけの静止画にする。アニメーションが消えることを注意書きで伝える |
| 拒否する | HEIC / HEIF | 「iPhone のカメラ設定を『互換性優先』にするか、JPEG に書き出してください」と案内する。Chrome / Edge / Firefox はデコードできない(外部ドキュメントのみ: caniuse。Chromium 153・Firefox 155 では実測のみ: [[T12-input-decode#結果\|T12]]) |
| 拒否する | SVG | ベクター画像を画素に変換すると劣化し、スクリプトを含められる形式でもあるため |
| 拒否する | TIFF など | デコードできないため |

- 入力の上限: ファイル 40MB、または 6,400万画素(64MP)を超えるものは拒否する。ブラウザのタブがメモリ不足で落ちるのを防ぐため。
  - 画素数は、デコードする前にヘッダーから読んだ寸法で確かめる(読めない画像は、デコードしたあとで確かめる)。デコードは 1 画素あたり約 4 バイトのメモリを使い、300KB の PNG(16384 × 16384)でも約 1GB になるため。根拠: 実測のみ([[T12-input-decode#結果|T12]]、[[input-image-decode]])
  - 判定の順番は、形式 → ファイルのバイト数 → 画素数(40MB を超える HEIC にも案内を出すため)。
- 形式は、拡張子ではなく、ファイルの先頭のバイト(シグネチャ・`ftyp` の brand)と「実際にデコードできたか」で判定する([[T12-input-decode#結果|T12]])。
  - `File.type`(MIME タイプ)は拡張子だけで決まり、拡張子が無いと空、付け替えると中身と違う値になる。そのため、先頭のバイトで判定できないときに、拒否の理由(HEIC・SVG・壊れた画像)を選ぶためだけに使う。根拠: 実測のみ(Chromium 153・Firefox 155)
  - ブラウザは ICO などもデコードできるが、上の表に無い形式は受け付けない。
  - Firefox 155 は、途中で切れた JPEG・PNG も、欠けた部分を白・透明にしてデコードする。これは検出しない。根拠: 実測のみ
- アニメーション WebP・APNG も最初のフレームの静止画になる。注意書きは GIF だけに出す(注意のコードが GIF だけのため)。根拠: 実測のみ([[T12-input-decode#結果|T12]])
- 変換で自動的に起きること(ヘルプに書く): 位置情報を含む EXIF は削除される。透過は保持される。色は sRGB に変換される。

## 7. アップロード(書き込み経路)

- widget から、プラグインの private ルート(例: `POST /_emdash/api/plugins/base64-image/upload`)を呼ぶ。
- ルートの権限は `content:create`(Contributor 以上。`packages/auth/src/rbac.ts:19`)。
- ルートの宣言: `methods: ["POST"]`、`request: { body: "json", maxBytes: 600_000 }`、`input: uploadRequestSchema`。書き方は [[T08-spike-route-body#結果|T08]] と [[emdash-plugin-route-body-limit]]。
  - body の上限(既定 1 MiB、最大 8 MiB)は、`request` を宣言したルートにだけ掛かる。宣言しないと、EmDash は body を上限なしに読む(12MB の JSON も受け取った)。根拠: 実測+公式ドキュメント(`packages/core/src/plugins/routes.ts:129`、`route-wire.ts:177`)
  - 600,000 バイトは、固定上限の `dataUrl`(500,000)と `thumb`(8,000)を入れた body(正しい入力で最大 511,515 バイト。`target.locale` を上限の 35 文字にし、ASCII 以外を `\uXXXX` で書いたとき。[[T18-upload-route#結果|T18]])に余裕を足した値。超えると、読む前か読みながら数えて 413 `INVALID_PLUGIN_REQUEST` になる。入力がスキーマに合わなければ 400 `VALIDATION_ERROR` で、ハンドラーは呼ばれない。根拠: 実測+公式ドキュメント
  - 画面からは `X-EmDash-Request: 1` を付けて呼ぶ(無いと 403 `CSRF_REJECTED`)。根拠: 実測+公式ドキュメント
  - body の parse・スキーマ・WebP の検証の CPU 時間は、固定上限の body でも 0.28ms(新しいプロセスでの 1 回目は 1.1ms)で、Workers Free の 10ms と比べて小さい。根拠: 実測のみ(Node 26、Apple M5 Pro)
- **1リクエストで1枚**だけ扱う。1 リクエストの処理とクエリ数を小さく保つため。
  - アップロード 1 回のクエリ数は、SQLite での実測で 75(ルートの固定費 1、フィールド定義 2、作成 30、`imageRefs` 1、取得 3、公開 38。作成と公開のそれぞれ 15 本は EmDash 本体の、メディアの使用状況の索引の更新)。i18n を設定したサイトでは 77。根拠: 実測のみ([[T18-upload-route#結果|T18]]、[[emdash-plugin-upload-route]])
  - Workers Free で D1 に送れるのは 1 呼び出し 1,000 クエリまでなので、収まる(公式ドキュメントのみ。[[cloudflare-workers-free-d1-limits]])。D1 の limits のページには「Free は 1 呼び出し 50」という記述が残っていて食い違う。EmDash 本体の保存も 55〜62 クエリ使うので、1,000 と読むのが妥当(推測のみ)。実際の D1 での数は [[T32-cloudflare-check|T32]] で確かめる([[T10-1-spec-d1-limits|T10-1]])。
- 入力:

```jsonc
{
  "dataUrl": "data:image/webp;base64,…",
  "thumb": "data:image/webp;base64,…",
  "width": 1280,
  "height": 853,
  "quality": 0.77,   // 圧縮時の画質。画像エントリの meta.quality に保存する
  "filename": "IMG_0001.jpg",
  "target": { "collection": "posts", "field": "cover", "entryId": "01J…", "locale": "ja" }  // entryId と locale は組にして、管理画面の URL から両方が分かるときだけ送る(新規作成の画面と、URL に ?locale= の無い編集画面では送らない。T23)
}
```

- 応答: `{ "ref": { "v": 1, "id": "01J…", "locale": "ja", "width": 1280, "height": 853, "alt": "" } }`。widget はこの参照をそのままフィールドの値にできる。
- エラー: ハンドラーは `PluginRouteError(code, message, status)` を投げる。EmDash はこれを HTTP ステータスと `{ "success": false, "error": { "code", "message" } }` に変換する。`details` は応答に含まれないので、画面の文言はコードだけで決める。根拠: 実測+公式ドキュメント(`packages/core/src/plugins/http-route-dispatch.ts:134`。[[emdash-plugin-route-errors]])。コードの一覧は `src/shared/errors.ts`。
- 処理の順番([[T18-upload-route#結果|T18]]):
  1. 検証する([[#8. サーバー側の検証]] の①)。その前に、`target.locale` をサイトに設定されたロケールと照らし合わせる(下記)。
  2. `ctx.content.create("b64_images", …)` で作成する。同じプラグインの `content:beforeSave`(②)もここで値を確かめ、拒否されたら 400 `IMAGE_ENTRY_INVALID`(何も作られない)。
  3. `imageRefs` にメタデータを保存する。
  4. `getVersioned` で最新の版を取得し、`publish` で公開する。
  5. 参照を返す。
- `imageRefs` を公開より先に保存するのは、公開で失敗したときに、作った画像を画像管理ページ(`imageRefs` を一覧する)から見つけて消せるようにするため。作成のあとで失敗したら、画像エントリをゴミ箱に移し(プラグインは完全削除できない)、500 `UPLOAD_FAILED` を返す。`imageRefs` の記録は残す。根拠: 実測+公式ドキュメント([[emdash-plugin-upload-route]])
- ロケール: 画像エントリはサイトの既定ロケールで作り(5.1)、参照の `locale` はそのロケールにする。`target.locale`(参照元のエントリのロケール)は、`imageRefs` の参照元にだけ記録する。i18n を設定したサイトでは設定されたロケールのどれか(表記は設定にそろえる)、設定していないサイトでは 35 文字までを受け付け、ほかは 400 `INVALID_TARGET`。ロケールの設定は `emdash` の `getI18nConfig()` で読む(`ctx.site.locale` は別の値)。根拠: 実測+公式ドキュメント
  - widget は、`target.entryId` を送るときは、そのエントリのロケールも送る。省くと参照元は既定ロケールで記録され、既定ロケール以外のエントリでは、保存時の参照元の記録(9 章)がロケールだけ違う参照元をもう 1 件足す。根拠: 実測のみ([[emdash-plugin-upload-route#参照元の記録(T20)との関係]])
- 公開まで行う理由: Contributor には公開権限がない(`content:publish_own` は Author 以上。`packages/auth/src/rbac.ts:28`)。標準 API で作成すると下書きのまま残り、サイトに表示されない。
- 必要な capability(プラグイン全体): `schema:read` / `content:read` / `content:write` / `content:publish` / `content:revisions:read` / `content:restore`([[T29-plugin-definition|T29]])
  - `content:restore` は、画像管理の一覧とゴミ箱への移動が `getTrashedVersioned` に使う(`content:read` は含まない。[[T21-orphan-routes#T29 への引き継ぎ|T21]])。宣言が足りないと、ルートは 500 になり、hook は警告だけを出して登録されない(beforeSave には `content:write`、afterSave・afterPublish・afterDelete には `content:read` が要る)。根拠: 実測+公式ドキュメント([[emdash-plugin-definition-registration]])
  - アップロードで使うのは `schema:read`(保存先のフィールド定義)・`content:write`(作成)・`content:publish`(公開)。`content:read` は `definePlugin` が自動で足す。`content:revisions:read` は [[#9. 参照元の記録と未使用画像の検出|9 章]]の判定で使う([[T18-upload-route#T29 がルートを登録する方法|T18]])。

## 8. サーバー側の検証

| 場所 | 検証内容 | 不正なとき |
|---|---|---|
| ① アップロード用ルート | ・保存先のフィールドが存在し、このプラグインの widget を使う `json` フィールドであること(`ctx.schema.getCollection` で `type` / `widget` / `options` を読む。`packages/core/src/plugins/types.ts:407`)<br>・`target.locale` がサイトのロケールであること(i18n を設定したサイトでは設定されたロケールのどれか、設定していないサイトでは 35 文字まで。[[#7. アップロード(書き込み経路)\|7 章]])<br>・`dataUrl` が `data:image/webp;base64,` で始まり、長さが `maxStoredBytes` 以下(固定上限 500,000)。長さはデコードする前に確かめる<br>・デコードした中身が静止画の WebP(RIFF / WEBP、`VP8 ` / `VP8L` / `VP8X`。アニメーションは拒否)で、ヘッダーから読んだ寸法が width / height と一致し、長辺が `maxEdge` 以下<br>・`thumb` が静止画の WebP で、長辺 96px 以下、data URL の長さで 8,000 バイト以下(WebP 本体で 5,982 バイト以下) | 拒否(HTTP 400。コードと理由の対応は [[T11-server-validation#T04 の理由とエラーコードの対応\|T11]]) |
| ② `b64_images` の `content:beforeSave` | ・作成(`isNew: true`)で、値の形(`base64ImageEntrySchema`)と、`src` の ① と同じ中身の検証。保存先のフィールドが分からないので、固定上限(保存 500,000 バイト・長辺 4,096px)を当てる。`meta.bytes` が WebP 本体のバイト数と一致すること。`image` が無い・`null` の作成も拒否する<br>・更新(`isNew: false`)で `image` が送られてきたら、値によらず拒否する(5.1)。`image` の無い更新は通す<br>・API / MCP / 管理画面 / プラグインの `ctx.content.create` など、どこからの書き込みでも実行する。クエリはしない | 拒否(`ContentSaveRejectedError`。422 `SAVE_REJECTED`)。日本語と英語を 1 行ずつ並べたメッセージで返す(英語は T11 の `message`。[[T19-image-entry-hook#決めたこと\|T19]]) |
| ③ 参照を持つコレクションの `content:beforeSave` | 対象は、このプラグインの widget を使う `json` フィールドのうち、送られてきたものだけ(`null` と空の配列は「画像なし」として通す)<br>・参照の形(`{ v, id, locale, width, height, alt }` の型、alt は 1,000 文字以内)<br>・ギャラリーの枚数が `maxItems` 以下で、同じ画像が重複していないこと<br>・参照している画像 ID が、すべて `imageRefs` に存在すること(ID の重複を除き、50 件ずつ `getMany`。ふつうは 1 クエリ)<br>・フィールド定義の読み出し(`ctx.schema.getCollection`)で、ほかに 2 クエリ使う。widget のフィールドが無いコレクションの保存でも、この 2 クエリは増える | 拒否(`ContentSaveRejectedError`。422 `SAVE_REJECTED`)。どのフィールドの何が問題かを、日本語と英語を並べたメッセージで返す(問題は 3 件まで。[[T16-reference-hook#決めたこと\|T16]]) |

- 保存 hook では書き込み元を判別できない(`runContentBeforeSave` には書き込み元のプラグインを除外する引数がない。`packages/core/src/plugins/hooks.ts:543`)。そのため、書き込み元ではなく中身で判定する。
- 処理の重さ: 約 100KB の data URL のデコードと WebP ヘッダーの解析は、`Uint8Array.fromBase64` で 0.011ms、`atob` で 0.149ms(実測のみ。[[#付録 A. 実測データ|付録 A.4]])。固定上限の入力でのルートの検証全体(JSON の parse・スキーマ・①・②)は、中央値 0.40ms / 0.93ms(`fromBase64` / `atob`)、新しいプロセスの 1 回目で 1.9ms / 3.1ms(実測のみ。Node 26。[[T11-server-validation#処理時間(Workers Free の CPU 時間は 10ms)|T11]])。
- ③の存在確認の影響: 管理者が画像を完全削除したあと、その画像を参照している投稿を保存しようとすると、保存が拒否される。widget 側では「画像が見つかりません」と表示し、削除ボタンで参照を外せるようにする。
  - seed で作った画像(`imageRefs` に記録が無い)を参照する投稿も拒否される。管理画面は毎回すべてのフィールドを送るので、タイトルだけを変えても保存できない。画像はアップロードで作る。根拠: 実測+公式ドキュメント([[T16-reference-hook#seed の画像の扱い|T16]])
  - ゴミ箱に入った画像を参照する保存は通る(`imageRefs` は完全削除まで残るため)。
- 保存 hook は管理画面の言語を知らない(event・ctx・リクエストの文脈のどれにも無い)。③のメッセージは訳されずに、保存の失敗の通知にそのまま出る(改行は空白になる)。そのため、日本語と英語を並べる。根拠: 実測+公式ドキュメント([[emdash-content-before-save]])
- ③の hook の処理時間は、クエリを含めて中央値 0.20ms(SQLite。実測のみ。[[T16-reference-hook#実測(スパイク)|T16]])。

## 9. 参照元の記録と未使用画像の検出

**記録(追記のみ)**
- アップロード時: `target.entryId` があれば、最初の参照元として記録する。アップロード用ルートの `ctx.content.create` では、このプラグイン自身の `content:afterSave` は呼ばれない(呼んだプラグインは除外される。`packages/core/src/emdash-runtime.ts:2147`)。根拠: 実測+公式ドキュメント([[T10-spike-after-save#結果|T10]])
- 保存時: 参照を持つコレクションの `content:afterSave` で、エントリの中の参照を読み取り、`imageRefs.owners` に追記する。
  - 参照元は `{ collection: event.collection, entryId: event.content.id, locale: event.content.locale, field }`(afterPublish も同じ)。参照として扱うのは、このプラグインの widget を使う `json` フィールドの値のうち、参照の形(`isBase64ImageRef`)に合うものだけ(ギャラリーは 1 枚ずつ)。根拠: 実測+公式ドキュメント([[T20-owner-tracking#結果|T20]])
  - 読むのは `event.content.data`(保存した下書き。公開版ではない)と、更新のときにある `event.content.liveData`(content テーブルの列の値。公開済みなら公開版)。下の判定で見る範囲と揃える。根拠: 実測+公式ドキュメント([[T10-spike-after-save#結果|T10]])
  - afterSave が呼ばれるのは、作成(`isNew: true`)と更新(保存・自動保存・メタデータだけの更新。`isNew: false`)だけ。管理画面の「公開」は保存してから公開するので、保存の側で呼ばれる。`b64_images` の保存でも呼ばれるので、参照を持たないコレクションは読み飛ばす。根拠: 実測+公式ドキュメント
  - 公開(`content:afterPublish`)でも同じ処理をする。API だけで公開したとき(一覧の一括公開など)は afterSave が呼ばれないため。afterPublish の `event.content.data` は公開したデータ。根拠: 実測+公式ドキュメント
  - クエリ数は、参照の形の値が無ければ 0(`b64_images` や、画像が空のエントリの保存も 0)。あれば、フィールド定義の 2(`ctx.schema.getCollection`)と `getMany` の 1(50 件ずつ)。参照元が増える画像 1 枚につき、さらに 2(`getVersioned` と `compareAndSet`)。記録済みなら書かないので、ふつうの保存・自動保存・公開は 3。どれも保存のリクエストと同じ呼び出しのクエリ数に入る。根拠: 実測+公式ドキュメント([[T20-owner-tracking#結果|T20]]、[[image-owner-tracking-hooks]])
  - 同時の保存: 「`getMany` → 追記 → `putMany`」では、同じ画像を参照するエントリを同時に保存・公開すると、あとの書き込みが先の追記を消す(プラグインが使えるトランザクションは無い)。書くときは `getVersioned` で読んだ版(`revision`)を `compareAndSet` に渡し、版が変わっていたら読み直す(最大 8 回)。ストレージの呼び出しに 20ms の待ちを入れた実測で、前者は 8 件の同時作成で 6 件の追記が消え、後者は消えなかった。根拠: 実測+公式ドキュメント([[emdash-plugin-storage-conditional-writes]])
  - 記録が無い画像(seed で作った画像、完全削除された画像)には記録を作らない(サムネイルなど、サーバーで作れない値が要るため)。記録が `imageRefsRecordSchema` に合わなくても、`owners` が配列なら追記する(ほかのキーはそのまま)。`owners` が配列でない記録には書かない。どれもログに出す([[T20-owner-tracking#決めたこと|T20]] の決定)。
  - afterSave は `after()` で実行され、保存の応答を待たせない(Workers では waitUntil。`packages/core/src/emdash-runtime.ts:5560`)。例外を投げると、後に続くプラグインの afterSave が呼ばれなくなる(既定の `errorPolicy` は `"abort"`)。例外は hook の中で受け止めてログに出し、`errorPolicy: "continue"` を指定する(`"continue"` の hook の例外は、EmDash がログに出さない)。`priority` は 50 にして、既定(100)のほかのプラグインの例外で飛ばされないようにする。根拠: 実測+公式ドキュメント([[emdash-after-save-payload]]、[[image-owner-tracking-hooks]])
- 保存時に参照元を削除しない理由: 下書きと公開版の二重管理や、hook が失敗したときのずれを扱わずに済むため。
- 複製はどの hook も呼ばない。複製先は元の公開版の値を持つ下書きになり、保存か公開をするまで参照元として記録されない。記録されると、1枚の画像の `owners` に複数並ぶ。根拠: 実測+公式ドキュメント
- i18n を有効にしたサイトで、画像フィールドを「翻訳しない」(`translatable: false`)にすると、EmDash は公開などのときに、同じ翻訳グループのほかのロケールのエントリへ値を写す。写された側の hook は呼ばれないので、その側を保存・公開するまで参照元として記録されない(写した元は記録される)。根拠: 公式ドキュメントのみ(`packages/core/src/database/repositories/content.ts:1341`)

**判定(画像管理ページを開いたときに行う)**
- 参照元ごとに `ctx.content.get` でエントリを取得する。`null` なら「参照元が削除された」(ゴミ箱と完全削除のどちらも)。
  - 参照元のコレクションが消されていると、`get` は例外を投げる(テーブルが無い)。そのときだけコレクションの一覧(`ctx.schema.listCollections`、2 クエリ。リクエストに 1 回)を読み、無ければ「参照元が削除された」にする。あれば例外のまま 500 にする(データベースの失敗を「削除された」と誤らないため)。根拠: 実測+公式ドキュメント([[T21-orphan-routes#結果|T21]])
- 列の値(`get` の `data`)と、`draftRevisionId` があればその下書きリビジョン(`getRevision`)の両方で、参照元の `field` に画像 ID が残っているかを確認する。
  - 下書きは、公開版の行とは別にリビジョンのテーブルに保存されている(`packages/core/src/emdash-runtime.ts:3516`)。一度も公開していないエントリの列の値は、作成したときの値。根拠: 実測+公式ドキュメント
  - 同じエントリはリクエストの中で 1 回だけ読み、列の値で見つかれば下書きは読まない。値は参照元の記録と同じ `readReferencedImageIds` で読み、単一画像かギャラリーかは値の形で決める。フィールドが消されていれば(列が無い)「参照元から外された」。根拠: 実測のみ([[T21-orphan-routes#結果|T21]])
- 判定結果は4種類:
  - **使用中**
  - **参照元が削除された**(ゴミ箱に入った場合を含む)
  - **参照元から外された**
  - **参照元なし**(アップロードしたが保存されなかった)
  - 画像の状態バッジは、参照元ごとの状態のうち、使用中 → 参照元が削除された → 外された の順で最初に見つかったもの(参照元がゴミ箱から戻ると、画像がまた要るため)。
- 判定結果とは別に、画像エントリ自身の状態(ゴミ箱に入っていない / ゴミ箱に入っている / エントリが無い)も返す。完全削除のボタンは、ゴミ箱に入った画像にだけ出すため([[T06-decision-trash-permission#結果|T06]])。値の名前は `src/shared/schema.ts` の `imageUsageSchema` / `imageEntryStatusSchema`([[T03-shared-contracts#結果|T03]])。
  - 0.39.1 では、capability `content:restore` の `ctx.content.getTrashedVersioned` が、ゴミ箱に入っているエントリだけを返す(`packages/core/src/emdash-runtime.ts:3877`)。`ctx.content.get` はゴミ箱に入ったものと無いものの両方で `null` なので、組み合わせると区別できる。`getTrashedVersioned` は、`get` が `null` のときだけ呼ぶ(ゴミ箱に入っていないエントリに呼ぶとクエリが多い)。根拠: 実測+公式ドキュメント([[T10-spike-after-save#結果|T10]])
  - `content:restore` を宣言して使う([[T21-orphan-routes#結果|T21]])。「記録があって `get` が `null` ならゴミ箱」とみなすと、記録だけが残った画像(完全削除の hook の失敗など)をゴミ箱と誤り、完全削除のボタンが 404 になるため。
- ゴミ箱に入っていない画像には、公開の状態(`entryPublication`)も返す。値は EmDash の `status` と同じ `published` / `draft` / `scheduled`(知らない値は `draft`)で、ゴミ箱・無い画像は null。サイトに出るのは `published` だけで、戻した画像と公開の前に止まった画像は `draft`。あわせて、参照元の全体の件数(`ownersTotal`。一覧に載せる参照元は先頭から 20 件)も返す。どちらも追加のクエリは使わない(`get` の `status` と記録の `owners` から決める)。根拠: 実測+公式ドキュメント([[T21-2-list-publish-status#結果|T21-2]])
- 判定はページ送りで行う。プラグインの `ctx.content.list` では ID の IN 検索ができず(`packages/core/src/plugins/types.ts:443`)、参照元ごとに取得するので、1 リクエストのクエリ数が件数に比例して増えるため。上限は 1 呼び出し 1,000 クエリ([[#2.2 プラットフォームの上限|2.2]])だが、応答時間を抑えるため、それより十分小さい予算で区切る([[T10-1-spec-d1-limits|T10-1]])。予算は 1 リクエスト 100 クエリ(ルートの固定費を含む)にした([[T21-orphan-routes#結果|T21]])。
  - 1 回に扱う件数は固定にせず、クエリ数の見積もりで決める。1 件のクエリ数は、参照元が 1 / 3 / 6(削除済み / 下書きなし / 下書きあり)、画像の状態が 2 / 5 / 3(ゴミ箱に入っていない / ゴミ箱 / 無い)。同じ参照元は、リクエストの中で 1 回だけ調べる。参照元がそれぞれ別の投稿だと、10 件で 50 を超える。根拠: 実測のみ([[emdash-plugin-content-query-counts]])
  - 見積もりは最悪の値で行う: 画像 1 枚につき 5、まだ読んでいない参照元のエントリ 1 件につき 6、参照元があればコレクションの一覧の 2(リクエストに 1 回)。予算に収まるだけ載せ、1 ページは最大 10 枚。参照元が 1 件ずつの画像なら 8 枚で、実際のクエリは 42(下書きなし)〜 90(画像がゴミ箱、参照元は下書きだけに画像)。根拠: 実測のみ(SQLite。[[image-management-routes]])
  - 並びは `imageRefs` の `createdAt` の新しい順(同じ時刻は ID の大きい順)。カーソルには最後に読んだ記録の `createdAt` と ID を入れる。EmDash のストレージのカーソルは、その記録が消えると先頭から読み直すので使わない(完全削除でページがずれないようにする)。根拠: 公式ドキュメントのみ(EmDash のカーソル。`packages/core/src/database/repositories/plugin-storage.ts:381`)。記録が消えても続きから読めることは実測のみ(単体テスト)
  - 1 枚だけで予算を超える画像(参照元のエントリが 16 件以上)は、その画像だけを扱うリクエストを続けて、1 回に 15〜16 件ずつ調べる。その間の応答は `items` が空で `nextCursor` がある(画面は続けて読む)。一覧に載せる参照元(記録の順に先頭から 20 件)の状態が分かり、どれかが使用中なら、残りは調べない。参照元 40 件の画像で 2〜3 リクエスト、1 回最大 98 クエリだった。根拠: 実測のみ

> [!warning] 「参照されていない」は「消しても安全」ではない
> 判定の対象は、現在のコンテンツ(公開版と下書き)だけ。古いリビジョンや、複製したまま保存も公開もしていないエントリからは、まだ参照されている可能性がある。警告文にもそう明記する。

## 10. 画像のライフサイクル

- 画像は作成後に変更しない。既存画像の再利用もしない。自動削除もしない。
- 削除は、画像管理ページから手動で行う。
  - **ゴミ箱への移動**: Contributor 以上(2026-09-24 に利用者が決定。[[T06-decision-trash-permission#結果|T06]])。プラグインのルートに `permission: "content:create"` を宣言し、ハンドラーで `ctx.content.delete("b64_images", id)` を呼ぶ。
    - `ctx.content.delete` は、呼び出した利用者の権限を確かめない(公式ドキュメントのみ。`packages/core/src/plugins/context.ts:897`)。権限の確認はルートの `permission` だけになる(省略すると `plugins:manage` で、管理者のみ。実測+公式ドキュメント。`skills/creating-plugins/references/api-routes.md:81`)。
    - EmDash の標準より緩い。標準 API では、Contributor は自分のコンテンツもゴミ箱に移せない(`content:delete_own` は Author 以上。`packages/auth/src/rbac.ts:22`。実測+公式ドキュメント)。そのため Contributor が、他人の投稿で使われている画像もゴミ箱に移せる。ゴミ箱に入った画像は、サイトに表示されなくなる(サイト側の取得は `deleted_at IS NULL` のものだけ。`packages/core/src/loader.ts:1341`。公式ドキュメントのみ)。
    - ゴミ箱から戻せるのは Editor 以上(標準 API の restore)。プラグインが作った画像は作成者(`authorId`)が空なので、`content:edit_any` で判定される(`packages/core/src/astro/routes/api/content/[collection]/[id]/restore.ts:44`)。根拠: 実測+公式ドキュメント
    - 画像管理ページでは、ゴミ箱に移す前に確認し、使用中の画像ならそのことを示す([[#11.5 画像管理ページ]])。
    - ルート(`images/trash`)は、`imageRefs` に記録のある画像だけを移す(無ければ 404 `IMAGE_NOT_FOUND`)。使用中でも移す(使用中かは画面が一覧の状態で確かめる)。もうゴミ箱に入っていれば成功として返す。クエリは 9。根拠: 実測のみ([[T21-orphan-routes#結果|T21]])
    - プラグインの `ctx.content.delete` では、`content:afterDelete` は呼ばれない(標準 API のゴミ箱への移動・完全削除では呼ばれる)。根拠: 実測+公式ドキュメント(`packages/core/src/emdash-runtime.ts:3705`、`:3759`)
    - ゴミ箱から戻した画像は下書き(公開版なし)になる。サイトの取得は公開済みのものだけなので、標準 API の `POST …/publish` で公開し直すまで表示されない。根拠: 実測(下書きになること)+公式ドキュメント(`packages/core/src/database/repositories/content.ts:1513`、`packages/core/src/loader.ts:1233`)
  - **完全削除**: 管理者のみ。標準の API `DELETE /_emdash/api/content/b64_images/{id}/permanent` を、ログイン中の管理者の権限で呼ぶ(`packages/core/src/astro/routes/api/content/[collection]/[id]/permanent.ts:14`。権限は `content:delete_permanent`)。
    - 完全削除のあと、`content:afterDelete`(`b64_images` で `permanent: true`)で `imageRefs` の記録を消す。hook は `priority: 50`・`errorPolicy: "continue"` で、失敗はログに出す。記録が残ると、一覧に「エントリが無い」画像として出る。根拠: 実測+公式ドキュメント([[T21-orphan-routes#結果|T21]])
- ゴミ箱に入っているかは `imageRefs` に記録しない。画像管理の一覧は画像エントリを読んで判定する。0.39.1 には戻したときの hook(`content:afterRestore`)があるが、プラグインの `ctx.content.delete` では hook が呼ばれず、記録を書く場所が増えるため([[T21-orphan-routes#結果|T21]])。
- プラグインは完全削除ができない(`skills/creating-plugins/references/sandbox-boundaries.md`)。ゴミ箱を自動で空にする処理も見当たらない。容量が戻るのは完全削除したときだけ。
- EmDash 標準の `b64_images` 一覧画面とゴミ箱画面は、1ページ100件分の base64 を読み込むので使わない(1件約 100KB)。
- 標準の編集画面からは、`b64_images` のエントリを保存も公開もできない。保存・自動保存・「Publish now」のたびに `image` を送り、保存 hook が拒否するため(「Unpublish」は通る)。根拠: 実測+公式ドキュメント([[T19-image-entry-hook#結果|T19]])

## 11. 管理画面 UI

### 11.1 共通方針

- コンポーネントは Kumo(`@cloudflare/kumo`)を使う(公式の field-kit と同じ)。
  - 管理画面の CSS はビルド済みで、プラグインのファイルを読まない。Tailwind のクラスは、管理画面の CSS にあるものだけを使い、無いものは style で書く。枠の色のクラス(`border-kumo-brand` など)は、層の外の `*` の `border-color` に負けて当たらないので、style で付ける。根拠: 実測+公式ドキュメント([[emdash-admin-plugin-ui-styling]])
  - 単一画像とギャラリーが共通で使う部品(ドロップゾーン・進捗・プレビュー・代替テキスト・エラー・「画像が見つかりません」)は `src/admin/parts/` に置く([[T22-widget-parts#結果|T22]])。
- 文言は日本語と英語を用意し、`<html lang>` で切り替える。どちらでもなければ英語にする(`packages/admin/src/locales/LocaleDirectionProvider.tsx:21`)。
  - 管理画面の設定で言語を変えると、再読み込みせずに `<html lang>` が書き換わる。部品はこの変化を監視して文言を切り替える(`src/client/i18n.ts` の `useLocale()`)。根拠: 実測+公式ドキュメント([[emdash-admin-locale-lang]]、[[T14-admin-i18n-api#結果|T14]])
- ファイル選択、並べ替え、削除は、すべてキーボードでも操作できるようにする。進捗は `aria-live` でスクリーンリーダーに伝える。
  - 画像の追加: ドロップゾーンは枠の全体が 1 つのボタンで、Tab で移り、Enter / Space でファイルの選択を開く。ボタンにフォーカスがある状態で Ctrl+V(Mac は ⌘V)を押すと、クリップボードの画像を貼り付けられる。ドロップはキーボードではできないので、選択と貼り付けで代える。
  - 貼り付けのイベントが届く要素はブラウザで違う(Chromium 153 はフォーカスのあるボタン、Firefox 155 は body)。`document` で受け、イベントの対象かフォーカスのある要素がドロップゾーンの中のときだけ扱う。根拠: 実測のみ([[admin-image-input-browser-behavior]])
  - 進捗の読み上げは、段階(読み込み・圧縮・サムネイルの作成・アップロード)と何枚目かが変わったときだけにする。画質を探すたびには読み上げない。
  - 処理中は、進捗の行の下に「処理が終わってから保存してください。」(英語は「Save after processing finishes.」)と出す。処理中に保存すると画像が外れるため(18 章の「処理中の保存」)。案内は `aria-live` の領域に入れず(段階が変わるたびに読まない)、キャンセルボタンの説明(`aria-describedby`)にする。ドロップゾーンのボタンから処理を始めると、widget はフォーカスをキャンセルボタンへ移すので、そのときに読まれる。根拠: 実測のみ(Chromium 153 の支援技術のツリーで、キャンセルボタンの説明になった。スクリーンリーダーでは確かめていない。[[T28-2-save-hint-alt-width#結果|T28-2]])
- widget は、アップロードの保存先(`target`)を、管理画面の URL(`/_emdash/admin/content/<collection>/<エントリ ID か new>` と `?locale=`)と props の `id`(`field-<slug>`)から求める。plugin widget には、コレクション・エントリ ID・ロケールが渡らない。`entryId` と `locale` は組にして、URL から両方が分かるときだけ送る。`?locale=` の無い画面(ダッシュボードなどから開いた編集画面)では参照元を送らず、保存のときに記録する。根拠: 公式ドキュメントのみ([[emdash-admin-content-editor-url]]、[[T23-upload-hook#結果|T23]])
- plugin widget には `readOnly` が渡されない(`packages/admin/src/components/ContentEditor.tsx:1833-1842`)。ただし、フィールドの並びは `<fieldset disabled={readOnly}>` の中にあり(`:1336`)、編集ロック中は widget の中のボタンと入力欄もブラウザが無効にする。`div` で受けるドロップだけは届くので、widget は自分の fieldset が `:disabled` のときにファイルを受け付けない。根拠: 実測+公式ドキュメント([[emdash-plugin-field-widget]]、[[T27-image-widget#決めたこと|T27]])
- 部品は、管理画面の入口(`src/admin.tsx`。descriptor の `adminEntry`)の export で管理画面に渡す: `fields`(widget。キーは `WIDGET_KINDS` の名前 `image` / `gallery`)、`pages`(画像管理ページ。キーは `IMAGES_PAGE.path`)、`contentListColumns`(一覧の列)。入口は読み込み時に一覧の列のマニフェストを取り始める(11.4)。プラグイン定義の `admin.fieldWidgets` / `admin.pages` はマニフェストに載るだけで、入口に部品が無いと、widget は標準の入力(`json` は textarea)になり、サイドバーにページの項目が出ない(コマンドパレットの項目は 404 の画面を開く)。根拠: 実測+公式ドキュメント([[emdash-admin-entry-assembly]]、[[emdash-plugin-definition-registration]])

### 11.2 単一画像 widget(`base64-image:image`)

```
空のとき        ┌──────────────────────────────┐
                │  画像をドロップ / 貼り付け          │
                │  [ファイルを選択]                 │
                └──────────────────────────────┘
処理中          圧縮中… 1280px / 画質 0.74   [キャンセル]
                処理が終わってから保存してください。
設定済みのとき   <img width height>(プレビュー)
                1280×853 · 保存サイズ 98.2KB · 画質 0.77
                代替テキスト [______________]   [差し替え] [削除]
```

- アップロードのタイミング: 圧縮が終わった時点で、すぐにルートへ送る。失敗したらその場にエラーを表示し、フィールドの値は変えない。
- キャンセルはエラーにせず、処理を始める前の表示に戻す(フィールドの値は変えない)。処理中に別の画像を選ぶと、前の処理を中断してから始める([[T23-upload-hook#結果|T23]])。
- 空のときに複数のファイルをドロップ・貼り付けされたら、受け付けずに「画像は 1 枚ずつ追加してください。」と表示する(EmDash 標準の画像フィールドのドロップ先と同じ。`packages/admin/src/components/media/ImageDropTarget.tsx:47`)。
- プレビュー:
  - 追加したばかりの画像は、手元にある data URL をそのまま表示する。
  - 保存済みの画像は、編集画面を開いたときに、プラグインのルート(`preview`)からまとめて取得する。1 回の要求は 10 件(`PREVIEW_MAX_IDS`)までで、超える分は分けて並行に送る(20 枚のギャラリーは 2 回)。1 件は最大 500,000 バイトで、20 件をまとめると応答は最大 10MB、JS の処理は約 7〜10.5ms になり、Workers Free の CPU 時間(10ms)に届くため。10 件なら最大 5MB・約 3.5〜5.6ms で、クエリは 21。根拠: 実測のみ(Node + SQLite。Workers では未実測。[[T17-admin-data-routes#結果|T17]])
- 代替テキストは任意入力。空欄のときは「装飾画像として扱われます」と注意を表示する。
  - 差し替えた画像の代替テキストは空にする(前の画像の説明を新しい画像に残さない。EmDash 標準の画像フィールドも、選び直すと新しいメディアの代替テキストになる。`packages/admin/src/components/ImageFieldRenderer.tsx:224-227`)([[T27-image-widget#結果|T27]])。
- 参照先の画像が見つからないときは、「画像が見つかりません」と表示し、削除ボタンを出す。
  - `preview` は、サイトに表示されない画像(ゴミ箱に入った・削除された・公開されていない・値が不正)の `image` を `null` で返す。ゴミ箱と削除は区別しない(区別には capability `content:restore` が要り、表示も変えないため。[[T17-admin-data-routes#結果|T17]])。
- 値が参照の形でないとき(seed や手での書き換え。`null` / `undefined` は画像なし)は、「画像の値が正しくありません」と説明を表示し、削除ボタンだけを出す。このままでは保存 hook(8 章③)が拒否するため。
- 保存済みの画像が `imageRefs` に記録されているか(保存できるか)は、開いたときには確かめない。記録の無い画像は seed で作ったものなどに限られ(13.1)、保存のときに hook ③ が理由と直し方を返すため([[T27-image-widget#結果|T27]])。
- フォーカス: 押したボタンが表示の切り替えで消えたら、今の表示の主な要素へ移す(処理を始めたらキャンセル、追加したら代替テキスト、キャンセル・失敗のあとは差し替え、画像を外したらドロップゾーン)。
- 編集ロック中は、EmDash がフィールドを `<fieldset disabled>` で包むので、ボタンと入力欄は無効になる。枠(`div`)へのドロップは届くので、widget が受け付けない。根拠: 実測+公式ドキュメント([[emdash-plugin-field-widget]])

### 11.3 ギャラリー widget(`base64-image:gallery`)

- 複数枚をまとめて選択・ドロップでき、1枚ずつ順に処理する(それぞれの進捗を表示)。
  - 受け付けたファイルは、先にまとめて形式を確かめる。HEIC などの受け付けない形式は、ほかのファイルの処理を待たずに失敗として表示する。`maxItems` を超える分は処理せず、ファイルごとに失敗として表示する。
  - 1 枚が終わるたびに値に加える。1 枚が失敗しても残りを処理し、失敗したファイルは値に加えずにエラーを出す。進捗は何枚目か(2 / 3 枚目)を出す([[T23-upload-hook#結果|T23]])。
- サムネイルを並べて表示する。ドラッグ、または ↑↓ ボタンで並べ替えられる。1枚ずつ削除や代替テキストの入力ができる。
  - ↑↓ は Enter / Space で押せる。端の ↑↓ は `disabled` にせず `aria-disabled` にする(フォーカスのあるボタンを `disabled` にすると、フォーカスが外れる)。並べ替え・削除は読み上げで伝える。削除したら次の画像(最後なら前の画像、無くなればドロップゾーン)へフォーカスを移す。
  - ドラッグは、行のつまみと縮小画像をつかむ。独自の種類のデータを運び、この widget の中で始まったドラッグだけを受け付ける(ファイルやほかのギャラリーの行は受け付けない)。
  - 1 枚ずつ差し替えられる。差し替えた画像の代替テキストは空にする(11.2 と同じ)。
- 「あと N 枚追加できます」と表示し、`maxItems` を超える追加は拒否する。上限に達したら、ドロップゾーンを押せなくして理由を出す。上限を超えている値(`maxItems` を小さくしたときなど)は、何枚削除すれば保存できるかを出す。
- 値が正しくないとき(`null` / `undefined` は画像なし)。どれも値を勝手に直さず、利用者に直させる。保存 hook(8 章③)が拒否するため([[T28-gallery-widget#結果|T28]])。
  - 配列でない値: 「ギャラリーの形ではありません」と、値を空にするボタンを出す。値が参照 1 つなら、ギャラリーの 1 枚目にするボタンも出す。直すまで画像を追加できない。
  - 参照の形でない要素: その位置に「データが正しくありません」と出し、削除と並べ替えだけをできるようにする。ほかの画像はそのまま使える。
  - 同じ画像が 2 回以上ある: 2 回目以降に、何枚目と重なっているかを出す。
- 編集ロック中は、ボタンと入力欄は無効になる(11.1)。つまみ(`draggable` の `div`)は無効にならないので、ファイルのドロップと同じく、並べ替えのドラッグも widget が受け付けない。根拠: 実測のみ([[gallery-widget-reorder-focus]])

### 11.4 コンテンツ一覧のサムネイル列(Q10)

- trusted プラグイン向けの `contentListColumns` で列を追加する(`packages/admin/src/lib/content-list-columns.tsx:23`)。
- 表示する画像:
  - 単一画像のフィールドがあれば、スキーマ上で最初のものを表示する。
  - なければ、最初のギャラリーの1枚目を表示し、「+N」で残りの枚数を添える。
- プラグインのフィールドを持つコレクションにだけ列を出す。どのフィールドがプラグインの widget かは、管理画面のマニフェスト(`GET /_emdash/api/manifest`)で判別する。`@emdash-cms/admin` の `fetchManifest` は、管理画面の Lingui が有効になる前に呼ぶと失敗するので、同じ要求を `emdash/plugin-utils` の `apiFetch` / `parseApiResponse`(プラグインの管理画面向け。Lingui を使わない)で送る。根拠: 実測+公式ドキュメント([[T24-list-column#結果|T24]])
  - 列の `collections` は同期関数で、一覧の画面はコレクションや利用者のロールが変わったときにだけ呼び直す(`packages/admin/src/components/ContentList.tsx:382-385`)。そのため、管理画面の入口の読み込み時にマニフェストの取得を始め、その結果で判定する。取得の前は列を出し、フィールドが無いと分かったコレクションではセルが何も描かない。根拠: 実測+公式ドキュメント([[emdash-admin-content-list-columns]])
  - 列の見出しは、管理画面の辞書にある「Image」のメッセージ ID を `label` にして、管理画面の言語で表示する(ja は「画像」)。文字列のままでは訳されない。根拠: 実測+公式ドキュメント([[emdash-admin-content-list-columns]])
- サムネイルは、そのページに表示中の全行(`visibleItems`)の分を、1ページにつき1回のリクエスト(`thumbnails`、100 件まで)でまとめて `imageRefs` から取得する。100行で最大約 810KB(サムネイル 8,000 バイト × 100)で、各行の base64 本体は読み込まない。
  - 0.39.1 の一覧は 1 ページ 20 行なので、1 回の要求は 20 件まで。取得したサムネイルは 1 分間覚えておき、ページを戻ったときなどに同じ画像を要求し直さない。根拠: 実測のみ([[T24-list-column#結果|T24]])
  - ルートは ID を 50 件ずつに分けて `getMany` を呼ぶ(100 件で 3 クエリ)。`getMany` は ID を分けずに IN 句に入れ、バインド変数を「ID の数 + 2」個使うので、D1 の上限(1 クエリ 100 個)を 99 件から超えて例外になる。根拠: 実測+公式ドキュメント(上限は node:sqlite で模擬した。[[T17-admin-data-routes#結果|T17]])
- 画像が未設定の行は「—」を表示する。参照先の画像が `imageRefs` に無い行(完全削除した・記録が無い)は、警告アイコンを表示する。
  - ゴミ箱に入った画像は `imageRefs` に残るので、サムネイルを表示する。区別するには `b64_images` を 1 件ずつ読む必要があり、100 行で最大 200 クエリと本体(1 件最大 500,000 バイト)の読み込みになるため([[T17-admin-data-routes#結果|T17]])。

### 11.5 画像管理ページ

- `admin.pages` と、管理画面の入口の `pages`(11.1)で登録する。パスは `/images`(`/_emdash/admin/plugins/base64-image/images`)、ラベルは管理画面の辞書にある「Images」の ID `an5hVd`、アイコンは `image`。部品は `src/admin/ImagesPage.tsx` の `ImagesPage`(props なし)。
  - サイドバーとコマンドパレットは、ラベルを管理画面の Lingui で訳す(`i18n._(label)`)。辞書のキーは Lingui の ID なので、文字列の「Images」は訳されず(日本語の画面でも「Images」)、本番のビルドでは「Uncompiled message detected!」の警告が出る。ID なら日本語は「画像」、英語は「Images」になり、警告も出ない。根拠: 実測+公式ドキュメント([[T25-images-page#結果|T25]]、[[emdash-admin-plugin-pages]])
- 一覧に出すもの: サムネイル、寸法、保存サイズ、参照元へのリンク、状態バッジ([[#9. 参照元の記録と未使用画像の検出]])、作成日時、公開の状態(下書きの画像はサイトに出ない)、参照元の全体の件数(載せきれない分は「ほか N 件」)。
  - 参照元は記録ごとに 1 行で並べ、フィールド・ロケール・状態を添える。リンク先は編集画面(`/_emdash/admin/content/<collection>/<エントリ ID>?locale=<ロケール>`)。削除された参照元はリンクにしない。
- 操作(ボタンは利用者のロールと画像の状態で出し分ける。表示のためだけで、権限はサーバーが判定する):
  - ゴミ箱への移動: ゴミ箱に入っていない画像。Contributor 以上。必ず確認し、使用中ならそのことを示す。
  - 完全削除: ゴミ箱に入った画像。管理者のみ。必ず確認し、使用中なら参照している投稿が保存できなくなることを示す。
    - 成功したら、コンテンツ一覧の列([[#11.4 コンテンツ一覧のサムネイル列(Q10)|11.4]])の覚え書きを消し、すぐにマニフェストを読み直す。列は取得したサムネイルを 1 分覚えていて、完全削除で表示が変わる(サムネイル → 警告アイコン)ため。消すだけだと、次に開いた一覧で、このプラグインのフィールドの無いコレクションに空の列が出た。ゴミ箱への移動と公開では、列の表示は変わらない。根拠: 実測のみ([[T25-2-page-registration-prep#結果|T25-2]])
  - 公開: 下書きの画像(ゴミ箱から戻した画像・アップロードの途中で止まった画像)。Editor 以上。標準 API の `POST /_emdash/api/content/b64_images/{id}/publish` を body なしで呼ぶ(`src/client/api.ts` の `publishImage`)。予約済みの画像には置かない(予約の日時に公開される)。根拠: 実測+公式ドキュメント([[T25-images-page#結果|T25]])
  - エントリの無い画像(記録だけが残ったもの)には操作が無い。

## 12. サイト側の描画

- プラグインは `resolveBase64Images(refs)` を提供する。ページで使う参照をまとめて渡すと、`get(ref)` を持つ値を返す。`get(ref)` は、参照が指す画像の `MediaValue` 互換の値(`src` は data URL、`alt` はその参照のもの)を返す。
  - ID ではなく参照を渡して引く。同じ画像を alt の違う複数の参照が指せるため(alt は参照ごとに持つ。[[#5.2 参照(投稿側フィールドの値)|5.2]])。画像は参照の `locale` と `id` で引き、ほかのロケールの結果は使わない。根拠: 推測のみ([[T15-site-resolve#結果|T15]] で決めた)
  - 中では `getEmDashCollection("b64_images", { where: { id: [...] }, locale })` を使う。IN 句は `packages/core/src/loader.ts:772`。
  - ID は 50 件ずつに分けて取得する(D1 のバインド変数は1クエリ100個まで)。1 回の呼び出しのバインド変数は「ID の数 + 7」(locale を指定したとき)なので、1 回に入る ID は 93 件まで。50 件なら余裕があり、EmDash 自身の IN 句の分割単位(`packages/core/src/utils/chunks.ts:17` の `SQL_BATCH_SIZE`)とも揃う。根拠: 実測+公式ドキュメント(D1 の上限は node:sqlite で模擬した。[[T09-spike-query-count#結果|T09]])
  - バイラインとタクソノミーは、本体のクエリに畳み込まれる(`packages/core/src/loader.ts:124`)。そのため、50 件までの 1 回の呼び出しは 1 クエリ。サイトにバイラインが 1 件でもあると、バイラインの補完のクエリが加わる。このプラグインで作った画像(authorId なし)では、リクエストあたり +1、バイラインのカスタムフィールドもあれば呼び出しごとにさらに +1 で、1 ページ(1 ロケール・50 件まで)は 1〜3 クエリ。標準の REST API や管理画面で作った画像(authorId あり)では、最悪で呼び出しごとに 4 クエリとリクエストあたり +2 になる。根拠: 実測+公式ドキュメント([[T09-spike-query-count#結果|T09]]、[[emdash-query-count-b64-images]])
- 描画は `emdash/ui` の `Image` を使う。data URL は responsive 変換の対象外なので、`<img src="data:…" width height loading="lazy" decoding="async">` がそのまま出力される(`packages/core/src/components/EmDashImage.astro`、`packages/core/src/media/responsive.ts:127`)。
- LCP の対象になる画像には `priority` を付ける。
  - 対象の画像が見つからない(`get` が `undefined`)と、どの画像にも付かないことがある。playground の一覧(`/posts/`)は描画できる最初のカバーに付け、詳細(`/posts/<slug>/`)はカバーに付ける(カバーの無い投稿はギャラリーの最初の画像。見つからないカバーは代わりの枠が上部を占めるので、ほかの画像には付けない)。Chromium 153 で LCP の要素がその画像になり、Layout Shift は 0 回だった。根拠: 実測のみ([[T26-playground-pages#結果|T26]])
- 画像が見つからないとき(ゴミ箱に入った・削除された)、値が不正なとき(seed や手での書き換え)、取得に失敗したときは、`get` が `undefined` を返し、警告ログを出す。例外は投げない(画像のためにページの描画を止めない)。
- 一覧ページ(カード表示)でもメイン画像を使う(Q12 は (a) を選択)。表示中のエントリの参照をまとめて1回で解決する。10件並べると HTML は最大約 1MB になる。
  - playground の一覧(10 件)と詳細(カバーとギャラリー 10 枚)は、どちらもページのクエリが 2 本(投稿 1、画像 1)だった。プロセスで最初の画像の取得だけ、`where` のためにタクソノミーの定義の読み出しが 1 本増える(`packages/core/src/loader.ts:1273`、結果はプロセスの中に持つ)。根拠: 実測+公式ドキュメント([[T26-playground-pages#結果|T26]]、[[playground-site-pages]])

```astro
---
import { getEmDashCollection } from "emdash";
import { Image } from "emdash/ui";
import { isBase64ImageRef, resolveBase64Images } from "emdash-plugin-base64-image/astro";

const { entries } = await getEmDashCollection("posts", { limit: 10 });
const refs = entries.map((entry) => entry.data.cover).filter(isBase64ImageRef);
const images = await resolveBase64Images(refs);
---
{entries.map((entry, i) => {
	const ref = entry.data.cover;
	const image = isBase64ImageRef(ref) ? images.get(ref) : undefined;
	return image && <Image image={image} priority={i === 0} />;
})}
```

## 13. 設定

### 13.1 seed

管理画面のスキーマ編集 UI では `widget` を指定できない(`packages/admin/src/components/FieldEditor.tsx:362`)。フィールドは seed / API / MCP のいずれかで作成する。

```jsonc
{
	"collections": [
		{
			"slug": "b64_images",
			"label": "Base64 Images",
			"hidden": true,
			"routable": false,
			"supports": [],
			"fields": [{ "slug": "image", "label": "Image", "type": "json", "required": true }]
		},
		{
			"slug": "posts",
			"label": "Posts",
			"supports": ["drafts", "revisions", "search", "seo"],
			"fields": [
				{ "slug": "title", "label": "Title", "type": "string", "required": true },
				{
					"slug": "cover",
					"label": "Cover",
					"type": "json",
					"widget": "base64-image:image",
					"options": { "maxStoredBytes": 100000 }
				},
				{
					"slug": "gallery",
					"label": "Gallery",
					"type": "json",
					"widget": "base64-image:gallery",
					"options": { "maxStoredBytes": 100000, "maxItems": 10 }
				}
			]
		}
	]
}
```

- プラグインは `b64_images` があるかを確かめ、無ければ作り方を書いたエラーのログを出す(保存と有効化は止めない)。プラグインからはコレクションを作れない(`ctx.schema` は読み取り専用)。
  - 確かめるのは、`plugin:activate`(管理者がプラグインを有効に戻したとき)と、プラグインのインスタンス(プロセス。Workers では isolate)ごとの最初の `b64_images` 以外の保存(`content:beforeSave`)。EmDash 0.39.1 には、`astro.config.mjs` で登録した native プラグインの起動時に呼ばれる hook が無い(`plugin:install` は呼ばれず、`plugin:activate` も起動時には呼ばれない)。クエリは最初の 1 回だけ増える(あれば 2、無ければ 1)。根拠: 実測+公式ドキュメント([[T29-plugin-definition#決めたこと|T29]]、[[emdash-native-plugin-lifecycle-hooks]])
  - 無いまま画像を上げると、アップロードのルートが 500 `IMAGE_COLLECTION_MISSING` を返す([[#7. アップロード(書き込み経路)|7 章]])。
- `b64_images` は上の構成で足りる。タイトル用のフィールドは要らない(作成・公開・取得・一覧ができ、管理画面の一覧とダッシュボードには ID が表示される)。根拠: 実測+公式ドキュメント([[T02-playground#結果|T02]])
  - `routable: false` は必須。プラグインが作るエントリには slug が無く、routable のままでは公開できない(`Cannot publish routable content without a slug`。`packages/core/src/database/repositories/content.ts:2305`)。
  - `hidden: true` で外れるのは、サイドバーとダッシュボードのクイックアクションだけ。ダッシュボードの件数と最近の更新には出る(画像本体は読まない)。
  - `supports: []` でも、公開すると内容をまるごと複製したリビジョンが 1 件できる(`content.ts:2308`)。
  - `image` の `required: true` は、省略を 400 で拒否する(標準の REST API で確認)。`null` は DB の NOT NULL 制約で 500 になるので、中身は [[#8. サーバー側の検証|8 章]] の②で拒否する。
- seed が適用されるのは、コレクションが 0 件のデータベースへの最初のリクエストと、セットアップ(開発では dev-bypass)のときだけ。既存のコレクションは変更されない(`packages/core/src/seed/apply.ts:217`)。
- seed に `b64_images` のエントリを入れても、それを参照する投稿は保存できない(`imageRefs` に記録が無いため。[[#8. サーバー側の検証|8 章]]③)。画像はアップロードで作る。

### 13.2 フィールドの `options`

| option | 対象 | 既定値 | 範囲 | 説明 |
|---|---|---|---|---|
| `maxStoredBytes` | image / gallery | 100000 | 10,000〜500,000 | data URL の最大長(バイト)。サーバー側の固定上限は 500000 |
| `maxEdge` | image / gallery | 1600 | 96〜4,096 | 長辺の上限(px) |
| `minQuality` | image / gallery | 0.6 | 0〜0.92 | 画質の下限 |
| `minEdge` | image / gallery | 480 | 96〜`maxEdge` | 縮小していく下限(px)。これを下回るとエラー |
| `maxItems` | gallery | 10 | 1〜20 | 最大枚数 |

- 範囲外の数値は範囲内に丸め、整数の項目は小数点以下を切り捨てる。数値でない値は既定値にする。サーバー(検証)とブラウザ(圧縮)は同じ関数 `normalizeFieldOptions`(`src/shared/options.ts`)で解釈する([[T03-shared-contracts#結果|T03]])。
- 範囲の理由: `maxStoredBytes` の上限は固定上限、下限は本体の予算をサムネイルの上限(8,000)より小さくしないため。長辺の下限はサムネイルの長辺(96px)。`minQuality` の上限は画質の上限(0.92、[[#6.3 リサイズと画質の方針(Q7)|6.3]])。`maxEdge` の上限 4,096 は 4K の幅(3,840px)を含み、これより大きい画像を固定上限(500,000)に収まる画質で作るのは難しいため(推測のみ)。`maxItems` の上限 20 は、ページの重さ(100KB × 20 枚で約 2MB)を抑えるため。後から広げても既存のデータは壊れないが、狭めると既存のギャラリーの保存が拒否されるので、小さく始めた。

### 13.3 `astro.config.mjs`

```js
import cloudflare from "@astrojs/cloudflare";
import react from "@astrojs/react";
import { d1 } from "@emdash-cms/cloudflare";
import { defineConfig } from "astro/config";
import emdash from "emdash/astro";
import { base64ImagePlugin } from "emdash-plugin-base64-image";

export default defineConfig({
	output: "server",
	adapter: cloudflare(),
	integrations: [
		react(),
		emdash({
			database: d1({ binding: "DB", session: "auto" }),
			// storage は指定しない(R2 を使わない)
			plugins: [base64ImagePlugin()],
		}),
	],
});
```

## 14. 配布とバージョン

- 最初の版は v0.1.0(タグ `v0.1.0`。2026-09-24。[[T34-release|T34]])。`package.json` の `version` と、プラグインの `version`(`src/server/plugin.ts` の `PLUGIN_VERSION`。descriptor と `definePlugin` が使う)を揃える。揃っていることはテストで確かめる(`tests/package-exports.test.ts`)。
- **npm には公開しない。** git 依存として配布する(例: `"emdash-plugin-base64-image": "github:<owner>/emdash-base64img-plugin#v0.1.0"`)。
  - npm 12 は git 依存を既定で拒否する(`allow-git` の既定が `none` で、`EALLOWGIT` になる)。利用者のサイトの `.npmrc` に `allow-git=root` を書く。`npm ci` を実行する CI やビルドの環境でも要る。根拠: 実測+公式ドキュメント([[npm12-git-dependency-policy]])
- 名前:
  - パッケージ名: `emdash-plugin-base64-image`
  - プラグイン ID: `base64-image`(`^[a-z0-9-]+$` を満たす。`packages/core/src/plugins/define-plugin.ts`)
  - widget: `base64-image:image` / `base64-image:gallery`
- プラグイン本体はリポジトリ直下に置く。npm はサブディレクトリを git 依存として入れられないため。
- TS ソースのまま配布する(`files: ["src"]`、ビルドなし)。
  - 公式プラグインも `"main": "src/index.ts"` で配布している(`packages/plugins/color/package.json`)。
  - ビルドがないので、git 依存でインストールするたびに `prepare` でビルドが走ることもない。npm 12 は依存の install スクリプト(git 依存の `prepare` を含む)を既定で止めるので、`prepare` でビルドする配布にすると、利用者に許可の設定が要る。根拠: 実測のみ([[npm12-git-dependency-policy]])
  - git 依存で入れたサイトで、Node アダプター(`astro dev` / `astro build` / `astro preview`)と Cloudflare アダプター(`astro build` + `wrangler dev`、`astro dev`)のすべてで、サーバー側・サイト側・管理画面の入口を読み込めた。Vite は `.ts` / `.tsx` の入口を外部化せずに変換する。根拠: 実測+公式ドキュメント([[T07-spike-git-dependency#結果|T07]]、[[git-dependency-ts-source]])
  - 利用者のサイトの `tsc` は、プラグインの `src` を利用者の設定で型チェックする(`astro check` はしない)。緩い設定(`strict: false`、lib が ES2022)と厳しい設定(`exactOptionalPropertyTypes` など)の代わりの tsconfig で、`npm run typecheck` のたびに確かめる([[T04-1-consumer-typecheck|T04-1]])。
- peer dependency: `emdash: "^1.8.0"`(v0.2.0 は `^1.7.0`、v0.1.0 は `^0.39.0`)、`react`、`@cloudflare/kumo`、`@emdash-cms/admin`
  - EmDash のマイナーバージョンが上がるたびに動作を確認し、範囲を広げる。
  - 範囲([[T01-scaffold]] で決め、[[T01-2-emdash-0-39|T01-2]] で 0.39 に変更): `@emdash-cms/admin: "^0.39.0"`、`@cloudflare/kumo: "2.6.0"`(`@emdash-cms/admin` 0.39.1 の依存と同じ版に固定)、`react: "^18.0.0 || ^19.0.0"`(`@emdash-cms/admin` 0.39.1 の peer と同じ)。開発には `emdash` / `@emdash-cms/admin` の 0.39.1 を使う。
  - v0.2.0 の範囲([[T35-emdash-1-7|T35]]): `@emdash-cms/admin: "^1.7.0"`、`@cloudflare/kumo: "2.19.0"`(`@emdash-cms/admin` 1.7.0 の依存と同じ版に固定)、`react` は同じ。開発には `emdash` / `@emdash-cms/admin` / `@emdash-cms/cloudflare` の 1.7.0 を使う。0.39 系と 1.7 系は Kumo の版が違うので、1 つの範囲にはまとめない。
  - v0.3.0 の範囲([[T36-emdash-1-8|T36]]): `@emdash-cms/admin: "^1.8.0"`。`@cloudflare/kumo` と `react` は v0.2.0 と同じ(`@emdash-cms/admin` 1.8.0 も Kumo 2.19.0 に依存する)。開発には `emdash` / `@emdash-cms/admin` / `@emdash-cms/cloudflare` の 1.8.0 を使う。
- dependency: `zod: "^4.6.7"`(`emdash` 1.8.0 が依存する 4.6.7 と同じ版を使う。v0.1.0 は `^4.5.4`)。
- GitHub リポジトリを非公開にする場合、サイトのビルド環境(Cloudflare Workers Builds など)に、そのリポジトリを読むためのトークンが必要になる。

## 15. リポジトリ構成・ツール・テスト

```
/                        ← パッケージのルート(git 依存でインストールされる対象)
├─ package.json          files: ["src"]、exports: "." / "./admin" / "./astro"
├─ src/
│  ├─ index.ts           createPlugin()・descriptor(base64ImagePlugin())
│  ├─ admin.tsx          管理画面の入口(widget・画像管理ページ・一覧の列を export する)
│  ├─ astro.ts           resolveBase64Images・型・type guard(サイト側で使う)
│  ├─ admin/             widget・画像管理ページ・一覧の列・共通の部品(parts/)・アップロードのフック(hooks/)
│  ├─ server/            plugin.ts(definePlugin)・ルート(routes/)・保存 hook と参照元の記録(hooks/)・検証
│  ├─ client/            入力画像の判定とデコード・圧縮(canvas)・サムネイル・文言・API クライアント
│  ├─ site/              サイト側の画像の解決(resolveBase64Images の本体)
│  └─ shared/            WebP ヘッダーの解析・参照のスキーマ・定数
├─ tests/                vitest(単体テスト)
├─ playground/           動作確認用の EmDash サイト(配布物には含めない)
├─ e2e/                  Playwright(Chromium・Firefox)
├─ plans/                仕様書
└─ references/           EmDash の clone(git 管理外)
```

**ツール**
- mise で固定した npm 12 を使い、ルートと `playground/` を npm workspaces でまとめる。
- TypeScript は strict。lint は oxlint、format は prettier。EmDash 0.39.1 は、lint に oxlint を、整形に oxfmt と prettier(`.astro` 用)を使っている(`package.json:24-27`、公式ドキュメントのみ)。このリポジトリは合意どおり prettier に統一する([[T01-1-workflow-docs-index|T01-1]])。

**テスト**

| 種類 | 対象 |
|---|---|
| 単体テスト(vitest) | WebP ヘッダーの解析、サーバー側の検証、参照のスキーマ、画質の探索処理(エンコーダーを差し替え可能にして試す)、参照元の判定 |
| widget のテスト(vitest + jsdom + Testing Library) | 操作と状態の遷移。jsdom には canvas がないので、エンコーダーはモックにする |
| E2E(Playwright、Chromium・Firefox) | 実ブラウザの canvas で「圧縮 → アップロード → 保存 → サイトに表示(img の width / height を確認)→ 一覧のサムネイル → 画像管理ページ」を通しで確認する。ほかに、widget の操作(キーボード・ドロップ・貼り付け・並べ替え・上限)、一覧の列、画像管理ページ(ロールごとの操作・ページ送り)、異常系、処理中の保存、編集ロック、編集画面の開き方ごとの保存先、サイトのページ、サーバー側の検証(API に直接送る)を確認する。Safari の検出は、toBlob が PNG を返すモックで確認する |

- `@emdash-cms/plugin-test` は使わない。sandboxed プラグイン向け(workerd とマニフェストが前提)のため(`packages/plugin-test/package.json`)。
- playground: 普段の開発は Node + SQLite で素早く確認し、`wrangler dev` + D1 でも動くことを確かめる。
  - Cloudflare 用の設定は `playground/wrangler.jsonc`・`astro.config.cloudflare.mjs`・`src/worker.ts`(D1 だけ。R2 と cron は使わない)。`npm run build:cloudflare -w playground` のあと `npm run preview:cloudflare -w playground`(`wrangler dev`)で動かす。ビルドしたサイトでは開発用ログインが使えないので、サンプルの投稿のスクリプトに API トークン(`--token`)を渡す([[T32-cloudflare-check|T32]])。
  - サイト側のページ(投稿の一覧 `/posts/`、詳細 `/posts/<slug>/`)と、アップロードのルートでサンプルの投稿を作るスクリプト(`playground/scripts/create-sample-posts.ts`)がある。seed には画像と投稿を入れない(seed の画像は `imageRefs` に記録が無く、それを参照する投稿は保存できないため)([[T26-playground-pages|T26]])。
  - E2E の入力画像(形式ごとの画像・大きすぎる画像・壊れた画像)は `e2e/fixtures/make-images.ts` で作り、git に入れない(40MB を超えるファイルを含むため)。macOS の `sips` と Playwright の Chromium を使う([[T26-playground-pages|T26]]、[[e2e-input-image-fixtures]])。
- E2E は `npm run test:e2e` で実行する(`npm run verify` には入れない)。playground の開発サーバーを空のデータベースで起動して動かし、終わったら止める。スクリーンリーダーでの読み上げ、OS からの本物のドラッグ、ヘッドレスでない Firefox での貼り付け、翻訳の切り替え、Safari の実機は手で確認する([[T31-e2e|T31]]、[[e2e-playwright-emdash-admin]])。
- Cloudflare の本番環境(Workers Free)でクエリ数と CPU 時間を測るのは任意。利用者のアカウントに手動でデプロイして行う。T32 では行っていない(2026-09-25 の利用者の判断で、今は行わない。手順の案は [[T32-cloudflare-check#デプロイして測る(任意・利用者の了承待ち)|T32]])。

## 16. 実装前の検証(スパイク)

問題が見つかったら、設計に戻る。

- [x] git 依存 + TS ソースのプラグインを、Vite(Node と workerd)が読み込めるか → 読み込めた。ビルドは入れない。npm 12 では、サイトの `.npmrc` に `allow-git=root` が要る。Cloudflare アダプターの `astro dev` では、最初のリクエストで 1 回だけ再読み込みが起きる([[T07-spike-git-dependency#結果|T07]]、[[#14. 配布とバージョン|14 章]]、[[#18. 既知の制約とリスク|18 章]])
- [x] プラグインのルートの body 上限(既定 1MiB。`skills/creating-plugins/references/sandbox-boundaries.md`)で、100KB の data URL を問題なくやり取りできるか → できる。「既定 1MiB」は `request` を宣言したルートだけの上限で、native も同じ(`maxBytes` で最大 8 MiB)。宣言しないと上限なし。アップロードのルートは `request: { body: "json", maxBytes: 600_000 }` を宣言する。100KB も固定上限の 500KB も受け取れた([[T08-spike-route-body#結果|T08]]、[[#7. アップロード(書き込み経路)|7 章]])
- [x] `resolveBase64Images` で画像を解決するのに、実際に何クエリかかるか(画像エントリの authorId によってバイライン取得のクエリが増えるかも含めて) → 50 件までの 1 回の呼び出しは 1 クエリ。このプラグインの画像(authorId なし)では、1 ページ 1〜3 クエリ。authorId のある画像はバイラインの補完で増える([[T09-spike-query-count#結果|T09]]、[[#12. サイト側の描画|12 章]])
- [x] canvas の WebP のファイルサイズが、ブラウザ間と cwebp とでどれだけずれるか → 同じ画素ならエンコーダーの差は小さい(Firefox は cwebp と同じ、Chromium は +0.2〜1.2%)。ずれの主な原因は縮小の方法で、上の 6.3 の方法に決めた([[T05-spike-canvas-webp#結果|T05]]、[[#A.5 ブラウザの canvas での確認|付録 A.5]])

## 17. 実装時に再確認する事項

> [!question] 合意内容のうち、実装時に確認・調整するもの
> - **ゴミ箱に移動できる権限**(決定済み): Contributor 以上のまま(2026-09-24、利用者の判断)。Editor 以上(`content:delete_any`)に揃える案は採らなかった。ルートの permission は `content:create`。→ [[T06-decision-trash-permission#結果|T06 の結果]]、[[#10. 画像のライフサイクル|10 章]]
> - **一覧の列を出すコレクションの判定方法**(決定済み、2026-09-24): `collections` は、一覧の画面がコレクションや利用者のロールが変わったときに `useMemo` の中で呼ぶ同期関数で、非同期の結果を待って呼び直させる方法は無い。管理画面の入口の読み込み時にマニフェストの取得を始め、取得した結果で判定する(取得の前は列を出し、セルがフィールドの有無で描き分ける)。`fetchManifest` は Lingui が有効になる前に失敗するので、同じ要求を `emdash/plugin-utils` の `apiFetch` / `parseApiResponse` で送る。→ [[T24-list-column#結果|T24 の結果]]、[[#11.4 コンテンツ一覧のサムネイル列(Q10)|11.4]]
> - **`content:afterSave` に渡される内容**(確認済み、2026-09-24): `content.data` は保存した下書きで、公開版ではない。更新のときは、content テーブルの列の値(公開済みなら公開版)が `content.liveData` に入る。`isNew` は作成で `true`、更新で `false`。公開・複製・ゴミ箱・復元では呼ばれない。`after()` で実行され、応答を待たせない(`packages/core/src/emdash-runtime.ts:3670`)。→ [[T10-spike-after-save#結果|T10 の結果]]、[[#9. 参照元の記録と未使用画像の検出|9 章]]
> - **`b64_images` の seed**(確認済み、2026-09-24): [[#13.1 seed|13.1]] の構成(`hidden: true` / `routable: false` / `supports: []` / `image` は json・必須)で足りる。タイトル用のフィールドは要らない。`routable: false` は必須(slug の無いエントリを公開するため)。公開すると、内容を複製したリビジョンが 1 件できる。→ [[T02-playground#結果|T02 の結果]]

## 18. 既知の制約とリスク

| 項目 | 内容 |
|---|---|
| ブラウザ | 管理画面は Safari 非対応(canvas で WebP を作れない) |
| 入力形式 | HEIC / HEIF は非対応 |
| アニメーション | GIF・アニメーション WebP・APNG は、最初のフレームの静止画になる。アニメーションが消える注意書きは GIF だけに出す([[#6.5 入力形式と上限(Q8)\|6.5]]) |
| Firefox でのデコード | Firefox 155 は、デコードの間(6,400 万画素の JPEG で 78〜92ms)画面を止め、その間の中断はデコードが終わってから届く。途中で切れた JPEG・PNG は、欠けた部分を白・透明にしてデコードする(検出しない)。libheif で作ったグリッドの AVIF はデコードできない(`INPUT_DECODE_FAILED`)([[T12-input-decode#結果\|T12]]) |
| 編集ロック | plugin widget には `readOnly` が渡らない(EmDash 側の制約)。編集ロックは、EmDash がフィールドを包む `<fieldset disabled>` に頼っている(ボタンと入力欄はブラウザが無効にし、枠へのドロップは widget が受け付けない。[[#11.1 共通方針\|11.1]])。EmDash の版が変わったら、実際の管理画面で確かめ直す。根拠: 実測+公式ドキュメント([[emdash-plugin-field-widget]]) |
| 処理中の保存 | **EmDash 1.7.0(v0.2.0)**: 新規作成の最初の保存では、widget が作り直され、処理中のアップロードは中断され、残りのファイルは処理されない(知らせは出ない)。既存の投稿では、保存の要求を送ってから応答が届くまでに widget が値に加えた画像は、応答のあともフォームに残り、次の自動保存で保存される(E2E で実測。両方のブラウザ。[[emdash-admin-save-flow]])。処理中の案内(11.1)は、新規作成のために残している。根拠: 実測のみ。**以下は 0.39.1(v0.1.0)のときの記述**: 画像の処理中に「Save」を押すと、保存の要求を送ってから応答が届くまでに widget が値に加えた画像が、フォームから外れる。EmDash が手動の保存の応答でフォームの値を置き換えるため(自動保存では置き換えない)。外れた画像のエントリは残る。アップロードのときに参照元が記録されているので、画像管理ページでは「参照元から外された」(`detached`)として出る。新規作成の最初の保存では、widget が作り直され、処理中のアップロードは中断され、残りのファイルは処理されない。どちらも知らせは出ない(E2E で実測。両方のブラウザ。[[T31-e2e#確かめたこと\|T31]])。根拠: 実測+公式ドキュメント(ギャラリーで 4 枚 → 1〜2 枚。[[gallery-widget-reorder-focus#4. 処理中に「Save」を押したとき(EmDash の挙動)]])。処理中は、両方の widget が進捗の行の下に「処理が終わってから保存してください。」と出す(11.1)。案内だけで、保存は止めない([[T28-2-save-hint-alt-width#結果\|T28-2]]) |
| 必須のギャラリー | 必須(`required`)のギャラリーでも、画像を全部消した `[]` のまま保存できる。EmDash の必須の確認は、値なし・`null`・空文字だけを拒否するため(単一画像の `null` は拒否される)。根拠: 公式ドキュメントのみ(`packages/core/src/api/handlers/validation.ts:196-221`。[[T28-gallery-widget#未解決・サブタスクの候補\|T28]]) |
| `b64_images` の無いサイト | サイトの seed に `b64_images` が無いと、編集者は最初のアップロードで初めて知る(widget がファイルの処理のあとに「画像を保存するコレクション b64_images がありません。サイトの設定を確認してください。」を出し、値は変えない)。サイトを作る人は、サーバーのログで直し方を知る。先に知らせる表示は作らない。根拠: 実測のみ([[emdash-admin-entry-assembly#5. b64_images の無いサイト]]、[[T30-admin-entry#b64_images の無いサイト(検討の結果)\|T30]]) |
| 画像管理ページの表示 | サイドバーのプラグインのページの項目は、ロールで絞られない(閲覧者にも出る)。閲覧者が開くと、一覧は 403 になり、ページは「寄稿者以上」と示す。根拠: 実測+公式ドキュメント([[emdash-admin-plugin-pages]]) |
| コマンドパレット | 管理画面のコマンドパレットで「Images」などと入力すると、非表示のコレクション `b64_images` も候補に出る。選ぶと、使わないとした標準の一覧(`/_emdash/admin/content/b64_images`。1 ページ 100 件の base64 を読む。[[#10. 画像のライフサイクル\|10 章]])に移る。根拠: 実測(候補に出ることと、移る先。[[T25-images-page#影響・サブタスクの候補\|T25]]、[[T29-plugin-definition#他のタスクへの影響・サブタスクの候補\|T29]])、推測のみ(一覧の重さは測っていない) |
| 一覧の列の見出し | 列の見出しは、管理画面の辞書にある「Image」のメッセージ ID を使って、管理画面の言語で表示する。EmDash の版が変わって辞書から「Image」が消えると、見出しに ID(`hG89Ed`)がそのまま出る。インストールした `@emdash-cms/admin` の辞書に ID があることは、単体テストで確かめている([[T24-list-column#結果\|T24]]) |
| 容量 | D1 の 500MB で約 2,500 枚(公開時にできるリビジョンを含む。[[#5.4 容量の目安\|5.4]])。使われなくなった画像は自動では消えず、プラグインからは完全削除もできない。使用量は Cloudflare のダッシュボードで監視する |
| バックアップ | D1 Time Travel(直近7日)だけ |
| D1 の 1 日の上限 | Free では、読み 500 万行・書き 10 万行 / 日を超えると、その日はクエリが失敗する(2026-09-01 から)。画像 1 枚のアップロードで、書き 93 行・読み 761 行(読みの 632 行は EmDash が書き込みの前に `sqlite_master` を全件読む分)。投稿の保存・公開は 1 回 38〜50 行を書く。書きの上限は、アップロードだけなら約 1,000 回 / 日にあたる。根拠: 実測+公式ドキュメント(wrangler dev のローカルの D1。本番の数え方が同じかは未確認。[[T32-cloudflare-check\|T32]]) |
| ページの重さ | 画像は HTML にインラインで埋め込まれる。一覧ページ10件で最大約 1MB、カバー1枚+ギャラリー10枚のページで約 1.1MB。圧縮すれば転送量はほぼ WebP 本体の合計まで下がる見込み(推測のみ) |
| 標準画面 | `b64_images` の標準の一覧画面・ゴミ箱画面は重い(1ページ100件 × 約 100KB)。標準の編集画面からは保存も公開もできない(保存 hook が `image` を送る更新を拒否する)。非公開にしたものは、標準の API の `POST …/publish` で公開し直す([[#10. 画像のライフサイクル\|10 章]]) |
| スコープ外 | 本文中の画像と OGP 画像には対応しない |
| 参照元の記録の同時書き込み | 同じ画像を参照するエントリを同時に保存・公開すると、参照元の記録の書き込みが重なる。版を確かめて書く(`compareAndSet`、最大 8 回)ので消えないが、8 回で書けなかった参照元は、そのエントリを次に保存・公開するまで記録されない。wrangler dev のローカルの D1 では、同じ画像を参照する 8 件の同時作成を 4 回くり返して、書き直しは 0 回、参照元は消えなかった(実測のみ)。本番の D1 での起きやすさは未確認([[T32-cloudflare-check\|T32]]、[[#9. 参照元の記録と未使用画像の検出\|9 章]]) |
| git 依存(npm 12) | 利用者のサイトの `.npmrc` に `allow-git=root` が要る([[npm12-git-dependency-policy]]) |
| 利用者の型チェック | 利用者のサイトの `tsc` は、TS ソースのまま配布する `src` を利用者の設定で検査する。このリポジトリでは、緩い設定と厳しい設定の代わりの tsconfig で確かめている([[T04-1-consumer-typecheck\|T04-1]])。TypeScript 5.x の実物での確認は、T07 の時点のコードだけ |
| マイグレーションのコマンド | `emdash migrate --from-config` は、Node が `node_modules` の中の `.ts` を読めないので失敗する。既定の `emdash migrate`(build のマニフェストを使う)は使える。EmDash は `--from-config` をローカルの調査用としている([[git-dependency-ts-source]]) |
| seed の画像 | seed で作った `b64_images` は `imageRefs` に記録が無く、それを参照する投稿は保存 hook で拒否される([[#8. サーバー側の検証\|8 章]]③) |
| 保存の拒否の文言 | サーバーは管理画面の言語を知らないので、保存 hook の拒否のメッセージは日本語と英語を並べる([[#8. サーバー側の検証\|8 章]]) |
| ほかのプラグインの保存 hook | 保存 hook(beforeSave)は priority 200 で動き、それより前に動くプラグインが変えた値を確かめる。priority が 200 より大きいプラグインの beforeSave が値を変えると、その値は確かめられない(対策はしていない)。根拠: 実測+公式ドキュメント(実行の順。[[emdash-plugin-definition-registration]])、推測のみ(そういうプラグインがほぼ無いこと) |
| Cloudflare の開発サーバー | Cloudflare アダプターの `astro dev` では、最初のリクエストでプラグインが依存の最適化に加わり、1 回だけ再読み込みが起きる。サイトの `vite.ssr.optimizeDeps.include` にプラグインを入れると起きない([[git-dependency-ts-source#Cloudflare アダプターの astro dev の再最適化\|T07]]) |

## 19. 対象外・将来の検討事項

- OGP 用に画像を返す公開ルート
- 既存画像の再利用(選択 UI)
- カード表示用の小さい派生画像(Q12 の (b)。実測値は [[#付録 A. 実測データ|付録 A.3]])
- 未使用画像の自動検出・自動削除(cron)
- npm での公開
- Safari 対応(EmDash 本体で、CSP に `'wasm-unsafe-eval'` を許可する変更が必要)
- アニメーション WebP・APNG・AVIF のシーケンスにも、アニメーションが消える注意書きを出す。判定はファイルの先頭で行える(WebP の `VP8X` のフラグ、APNG の `acTL`、AVIF の `avis`)が、注意のコードと文言の追加が要る([[T12-input-decode#未解決・サブタスクの候補|T12]])
- 既存の `b64_images`(seed や移行で作ったもの)を `imageRefs` に登録する機能。サムネイルはブラウザでしか作れないので、管理画面から行う必要がある([[T16-reference-hook#未解決・サブタスクの候補|T16]])。アップロードの途中(作成と `imageRefs` の保存の間)で処理が止まったときや、`imageRefs` の保存に失敗したときに残るエントリも、この機能で拾える([[T18-upload-route#未解決|T18]])
- 画像管理ページに、ゴミ箱から戻す操作(編集者以上。標準 API の `POST /_emdash/api/content/b64_images/{id}/restore`)を置く。今は、標準 API で戻し(標準の画面は 1 ページ 100 件の base64 を読むので使わない)、戻した画像(下書き)を画像管理ページの「公開」で公開し直す([[T25-images-page#影響・サブタスクの候補|T25]])。API トークンを作れるのは管理者だけなので、編集者は、管理者に頼むか、標準の画面のゴミ箱の「復元」で戻すことになる(標準の画面は、開くだけで一覧 100 件とゴミ箱 50 件の画像の本体を読み込む。[[readme-install-verification]])
- 記録だけが残った画像(画像管理の一覧の `missing`。完全削除の hook の失敗などで、`b64_images` のエントリが無いのに `imageRefs` の記録がある)の記録を、画像管理ページから消す操作([[T21-orphan-routes#未解決・サブタスクの候補|T21]])
- 必須(`required`)の画像フィールドで画像が無いときの表示。EmDash 標準の画像フィールドは「This field is required」を出すが、widget は出さない(必須の確認は EmDash の保存の検証が行う)。揃えるなら、辞書に文言を足して空の表示の下に出す([[T27-image-widget#未解決・サブタスクの候補|T27]])
- サイトのビジュアル編集から `?field=<slug>` で開いたときに、単一画像の widget にフォーカスを移す。管理画面は `#field-<slug>` を `focus()` するが、単一画像の widget は `id` を根の fieldset に付けているのでフォーカスできず、body のままになる(スクロールはする)。fieldset に `tabIndex={-1}` を付ける案がある(推測のみ。[[emdash-plugin-field-widget]])。ギャラリーは `id` をドロップゾーンのボタンに付けていて、フォーカスが移る([[T28-gallery-widget#決めたこと|T28]])

## 20. 決定ログ

| # | 論点 | 決定 | 主な根拠 |
|---|---|---|---|
| Q1 | なぜ base64 か | R2 を使わない(支払い情報を登録せずに運用する) | R2 はサブスクリプションのチェックアウトが必要(公式ドキュメントのみ) |
| Q2 | スコープ | 単一画像とギャラリー。本文中の画像と OGP は対象外 | 本文ブロックの編集 UI は Block Kit のみ(公式ドキュメントのみ) |
| Q3 | 保存形式 | `json` フィールド、`MediaValue` 互換の形 | 標準の `Image` が data URL をそのまま描画できる(公式ドキュメントのみ) |
| Q4 | 画像本体の置き場所 | 非表示コレクション `b64_images` に置き、フィールドには参照だけを持つ | 画像を投稿に直接持たせると、管理画面の一覧が 146.9MB になる(実測+公式ドキュメント) |
| Q5 | ライフサイクル | 変更しない・再利用しない・自動削除しない。参照元をプラグインストレージに記録し、画像管理ページで警告を出す | プラグインは完全削除できない。D1 は1リクエスト50クエリまで(公式ドキュメントのみ。決めた時点の理解で、Workers Free で D1 に送れるのは 1 呼び出し 1,000 クエリまでと分かった。[[T10-1-spec-d1-limits\|T10-1]]) |
| Q6 | サイズ予算 | 保存する data URL で 100,000 バイト以下 | 利用者の選択 |
| — | ブラウザ | Safari は対象外。canvas で WebP を作る | Safari は WebP を作れない(外部ドキュメントのみ)。WASM は CSP で禁止されている(公式ドキュメントのみ) |
| Q7 | リサイズと画質 | 画質の下限(0.60)を守り、収まらなければ縮小する(1600 → 480px) | 写真5枚で検証(実測のみ) |
| Q8 | 入力形式 | JPEG / PNG / WebP / AVIF / BMP / GIF(静止画にする)を受け付ける。40MB・64MP まで | HEIC は Chrome / Firefox で扱えない(外部ドキュメントのみ) |
| Q9 | widget の仕様 | [[#11. 管理画面 UI]] のとおり | 公式ドキュメントのみ |
| Q10 | 一覧のサムネイル | 最初のバージョンに含める | `contentListColumns` / `visibleItems`(公式ドキュメントのみ) |
| Q11 | サーバー側の検証 | ルート・画像エントリの保存 hook・投稿の保存 hook の3か所 | デコードと解析は 0.011〜0.149ms(実測のみ) |
| Q12 | 一覧ページの画像 | メイン画像を使う(派生画像は作らない) | 利用者の選択 |
| Q13 | 配布 | npm には公開しない。git 依存で配布する | 利用者の選択 |
| Q14 | 構成とテスト | [[#15. リポジトリ構成・ツール・テスト]] のとおり | — |
| — | 対象の EmDash の版(2026-09-24) | 0.39.1(peer は `^0.39.0`)。公開から 3 日未満だったので、`~/.npmrc` の `min-release-age` の例外として入れた | npm の 0.38.0 には必要な capability が無い(実測)。0.39.x にはある(公式ドキュメントのみ)。利用者の選択([[T01-2-emdash-0-39\|T01-2]]) |
| — | サイト側の API の形(2026-09-24) | `resolveBase64Images(refs)` の結果から、参照を渡して `get(ref)` で引く(ID では引かない) | alt は参照ごとに持つので、ID だけでは alt が決まらない([[T15-site-resolve\|T15]]) |
| — | EmDash 1.7 系への対応(2026-12-05) | v0.2.0 で、対象を 1.7.0 にした(peer は `emdash` と `@emdash-cms/admin` が `^1.7.0`、`@cloudflare/kumo` が `2.19.0`)。0.39 系は v0.1.0 を使う | 1.7.0 で型検査・unit test・E2E が通る(実測のみ)。プラグイン本体の動作の変更は不要だった。Kumo の版が違うので、両方を 1 つの範囲にはしない([[T35-emdash-1-7\|T35]]) |
| — | EmDash 1.8 系への対応(2026-12-29) | v0.3.0 で、対象を 1.8.0 にした(peer は `emdash` と `@emdash-cms/admin` が `^1.8.0`)。1.7 系は v0.2.0 を使う | プラグイン本体の動作の変更は不要だった。1.8.0 の hook の型に合わせて `content:beforeSave` の引数の型を書いた。確かめたのは 1.8.0 だけなので、peer の下限も 1.8.0 にした([[T36-emdash-1-8\|T36]]) |

---

## 付録 A. 実測データ

> [!info] 計測環境
> - macOS(ローカル)、Node 26.10.0、cwebp 1.6.0(libsharpyuv 0.4.2)、ImageMagick(Lanczos でリサイズ)
> - 写真は、EmDash テンプレートの seed に含まれる Unsplash の写真5枚を 2400×1600 で取得して使った。
> - ブラウザの canvas ではなく cwebp で計測したので、実際のブラウザの値とは多少ずれる可能性がある。

### A.1 一覧データの JSON 処理(画像を投稿に直接持たせる案。不採用)

計測したときの前提: 画像1枚 = WebP 本体 100,000 バイト(data URL 約 133KB)。根拠は実測のみ。

| ケース | ペイロード | JSON の parse + stringify(中央値) |
|---|---|---|
| 管理画面の一覧 100件(カバーのみ) | 13.4MB | 6.8ms |
| 管理画面の一覧 100件(カバー+10枚ギャラリー) | 146.9MB | 87.5ms |
| サイト側 10件(カバーのみ) | 1.3MB | 0.6ms |
| サイト側 10件(カバー+10枚ギャラリー) | 14.7MB | 6.8ms |

### A.2 保存 100,000 バイト(WebP ≤ 74,982 B)に収まる最高画質(cwebp の `-q`)

| 写真 | 1920px | 1600px | 1280px | 1024px | 800px |
|---|---|---|---|---|---|
| p1 | 34 | 55 | 77 | 84 | 90 |
| p2 | 76 | 80 | 86 | 91 | 94 |
| p3(細部が多い) | 13 | 22 | 37 | 60 | 80 |
| p4 | 26 | 40 | 59 | 77 | 84 |
| p5(単純) | 89 | 92 | 95 | 97 | 100 |

### A.3 カード用の派生画像: 保存 30,000 バイト(WebP ≤ 22,482 B)に収まる最高画質(参考。不採用)

| 写真 | 640px | 512px |
|---|---|---|
| p1 | 49 | 76 |
| p2 | 83 | 88 |
| p3 | 49 | 76 |
| p4 | 54 | 75 |
| p5 | 94 | 97 |

### A.4 サーバー側の検証処理の重さ

- 入力: p4 を 1024px・画質 77 でエンコードしたもの(WebP 74,668 B、data URL 99,583 バイト)
- base64 のデコード + WebP ヘッダーの解析(20回の中央値):
  - `Uint8Array.fromBase64`: 0.011ms
  - `atob` + ループ: 0.149ms
- 実装([[T04-webp-utils|T04]] の `parseWebpDataUrl`)では、Node 26 で 0.009ms(`fromBase64`)/ 0.062ms(`atob`)、Chromium 153・Firefox 155 でも 0.15ms 以下だった(実測のみ。[[webp-data-url-validation]])。
- ルートの検証全体([[T11-server-validation|T11]] の `validateUpload` と `validateImageEntry`、JSON の parse とスキーマを含む)は、固定上限(data URL 500,000 バイト)の入力で、中央値 0.40ms(`fromBase64`)/ 0.93ms(`atob`)、新しいプロセスの 1 回目で 1.9ms / 3.1ms だった(実測のみ。Node 26。[[server-image-validation]])。

### A.5 ブラウザの canvas での確認

[[T05-spike-canvas-webp|T05]] で、Chromium 153 と Firefox 155(Playwright 1.63.0、macOS、Apple M5 Pro)の `toBlob("image/webp")` を、A.2 の cwebp と比べた。全データと再現のコードは [[canvas-webp-encoding]]。根拠: 実測のみ

保存 100,000 バイトに収まる最高画質。各セルは「cwebp / Chromium / Firefox」。Firefox は 6.3 の方法(`createImageBitmap` の `resizeQuality: "high"`)で、Chromium は `drawImage`(`imageSmoothingQuality = "high"`、ソフトウェア描画)で縮小した。

| 写真 | 1600px | 1280px | 1024px | 800px |
|---|---|---|---|---|
| p1 | 55 / 57 / 55 | 77 / 78 / 77 | 84 / 85 / 84 | 90 / 91 / 90 |
| p2 | 80 / 81 / 80 | 86 / 87 / 86 | 91 / 91 / 91 | 94 / 94 / 94 |
| p3 | 22 / 26 / 22 | 37 / 45 / 36 | 60 / 70 / 60 | 80 / 83 / 80 |
| p4 | 40 / 43 / 39 | 59 / 66 / 58 | 77 / 79 / 77 | 84 / 86 / 84 |
| p5 | 92 / 92 / 91 | 95 / 95 / 95 | 97 / 97 / 97 | 100 / 99 / 99 |

- Chromium では、6.3 の方法(`createImageBitmap` の `resizeQuality: "high"`)で縮小しても、ほぼ同じ結果だった(5 枚中 4 枚はすべての条件で同じサイズ)。
- Chromium の出力は `VP8X` + `ICCP`(sRGB)+ `VP8 ` で、Firefox より 482 B 大きい。サイズの判定は Blob のサイズのままでよい。
- 採用される長辺と画質は、ブラウザと GPU の有無で変わる。E2E では値を固定しない。

## 付録 B. 参考資料

### EmDash(`references/emdash/`、0.39.1)

| パス | 内容 |
|---|---|
| `skills/creating-plugins/SKILL.md` | プラグインの形式(sandboxed / native)と capability |
| `skills/creating-plugins/references/admin-ui.md` | field widget(sandboxed で使える要素、native の React) |
| `skills/creating-plugins/references/sandbox-boundaries.md` | ルートの body 上限(既定 1MiB は `request` を宣言したルートだけ)、完全削除できないこと |
| `skills/creating-plugins/references/storage.md` | プラグインストレージの API(`getMany` / `putMany`) |
| `packages/admin/src/components/ContentEditor.tsx:1806` | plugin widget の解決方法と、widget に渡される props |
| `packages/admin/src/router.tsx:440` | 管理画面の一覧は 100件ずつ取得する |
| `packages/admin/src/lib/content-list-columns.tsx:23` | 一覧の列を追加する拡張 |
| `packages/admin/src/components/FieldEditor.tsx:362` | スキーマ編集 UI では widget を指定できない |
| `packages/admin/src/components/editor/PluginBlockNode.tsx:41` | 本文ブロックの定義は Block Kit のみ |
| `packages/core/src/database/repositories/content.ts:760` | 一覧取得は `SELECT *` |
| `packages/core/src/cleanup.ts:37` | リビジョンは最大 50件残る |
| `packages/core/src/api/parse.ts:13` | 標準 API のリクエスト body の上限は 10MB(プラグインのルートには当てはまらない) |
| `packages/core/src/plugins/routes.ts:129` / `route-wire.ts:177` | プラグインのルートの body は、`request` を宣言したときだけ上限付きで読む |
| `packages/core/src/plugins/http-route-dispatch.ts:49-79` | プラグインのルートの権限・API トークンのスコープ・CSRF の確認 |
| `packages/core/src/schema/zod-generator.ts:174` | `json` フィールドはサーバー側で中身を検証しない |
| `packages/core/src/components/EmDashImage.astro` / `packages/core/src/media/responsive.ts:127` | data URL をそのまま描画する |
| `packages/core/src/astro/middleware/csp.ts:92` / `auth.ts:301` | 管理画面の CSP |
| `packages/core/src/search/fts-manager.ts:111` | 検索は FTS5 の仮想テーブル |
| `packages/core/src/query.ts:769` / `loader.ts:772` | ロケールの決まり方、IN 句 |
| `packages/core/src/plugins/types.ts:407` / `:443` / `:544` | スキーマ情報・一覧の絞り込み条件・`ContentAccess` |
| `packages/core/src/plugins/hooks.ts:543` | beforeSave では書き込み元のプラグインを除外できない。`errorPolicy: "continue"` の hook は、拒否の例外も捨てられる |
| `packages/core/src/plugins/save-rejection.ts` | 保存 hook から保存を拒否する例外(`ContentSaveRejectedError`) |
| `packages/core/src/emdash-runtime.ts:513` | 保存 hook の拒否の応答(422 `SAVE_REJECTED`)。ほかの例外は 500 `CONTENT_HOOK_ERROR` |
| `packages/admin/src/router.tsx:1097` | 保存の失敗の通知(`message` をそのまま出す) |
| `packages/admin/src/router.tsx:1483` | 「Publish now」は保存してから公開する |
| `packages/core/src/emdash-runtime.ts:2151` | プラグインの `ctx.content.create` は、保存 hook の拒否を通常の `Error`(`code: "SAVE_REJECTED"`)にする |
| `packages/core/src/emdash-runtime.ts:3632` | `supports` に `revisions` の無いコレクションの更新は、公開中の値を書き換える |
| `packages/core/src/astro/middleware/auth.ts:270` | MCP は Bearer のトークンでしか呼べない |
| `packages/core/src/database/repositories/plugin-storage.ts:174` | プラグインストレージの条件付きの書き込み(`getVersioned` / `compareAndSet`) |
| `packages/core/src/database/migrations/077_plugin_storage_revisions.ts` | プラグインストレージの版(`revision`)を、書き込みのたびに変える |
| `packages/core/src/plugins/hooks.ts:630` | hook の `errorPolicy`(`"continue"` の hook の例外はログに出ない) |
| `packages/core/src/database/instrumentation.ts:83` | 開発サーバーのクエリログ(応答のあとに実行された hook のクエリは出ない) |
| `packages/core/src/emdash-runtime.ts:3516` / `:5560` | 下書きはリビジョンに保存される、afterSave は遅れて実行される |
| `packages/auth/src/rbac.ts:19` | 権限(content:create / delete_own / publish_own) |

### 外部ドキュメント

- Cloudflare R2 Get started: https://developers.cloudflare.com/r2/get-started/
- Cloudflare R2 Pricing: https://developers.cloudflare.com/r2/pricing/
- Cloudflare D1 Limits: https://developers.cloudflare.com/d1/platform/limits/
- Cloudflare D1 Import and export data: https://developers.cloudflare.com/d1/best-practices/import-export-data/
- Cloudflare Workers Limits: https://developers.cloudflare.com/workers/platform/limits/
- Can I use - toBlob の `image/webp`: https://caniuse.com/mdn-api_htmlcanvaselement_toblob_type_parameter_webp
- Can I use - HEIF/HEIC: https://caniuse.com/heif
- Can I use - AVIF: https://caniuse.com/avif
- MDN `HTMLCanvasElement.toBlob()`: https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/toBlob
- MDN CSP `script-src`(`'wasm-unsafe-eval'`): https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src
