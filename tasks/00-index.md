---
title: タスク一覧
aliases:
  - base64-image プラグイン タスク一覧
tags:
  - task
  - index
created: 2026-09-23
spec: "[[base64-image-plugin-spec]]"
---

# タスク一覧

> [!summary] 概要
> [[base64-image-plugin-spec|仕様書]] の合意内容を、並列に進められるように 34 個のタスクに分けたもの。
> - 依存関係から決まる「ウェーブ」は 0〜7 の 8 段。ウェーブ N を「フェーズ N」として、ブランチ `phase/N` で進める。同じウェーブのタスクは同時に進められる。
> - 各タスクは、変更してよいファイルを分けてある。そのため、同じウェーブのタスクを別々のブランチで進めても衝突しにくい。
> - 各タスクのノートの frontmatter に、依存(`depends_on`)・後続(`blocks`)・変更してよいファイル(`files`)・状態(`status`)を書いてある。
> - 予定外の作業は、サブタスク `TNN-M` として追加する(現在 40 件: [[T01-1-workflow-docs-index|T01-1]]、[[T01-2-emdash-0-39|T01-2]]、[[T02-1-prettier-storage-capacity|T02-1]]、[[T04-1-consumer-typecheck|T04-1]]、[[T05-1-spec-browser-results|T05-1]]、[[T07-1-spec-distribution|T07-1]]、[[T08-1-spec-route-body|T08-1]]、[[T09-1-spec-locale-query-count|T09-1]]、[[T10-1-spec-d1-limits|T10-1]]、[[T11-1-handoff-server-results|T11-1]]、[[T12-1-handoff-input-decode|T12-1]]、[[T16-1-handoff-save-hook|T16-1]]、[[T16-2-image-refs-batches|T16-2]]、[[T17-1-preview-limit-reason|T17-1]]、[[T18-1-handoff-upload-route|T18-1]]、[[T18-2-invalid-target-message|T18-2]]、[[T19-1-handoff-image-entry-hook|T19-1]]、[[T20-1-handoff-owner-tracking|T20-1]]、[[T21-1-handoff-orphan-routes|T21-1]]、[[T21-2-list-publish-status|T21-2]]、[[T22-1-admin-css-test-helper|T22-1]]、[[T22-2-handoff-widget-parts|T22-2]]、[[T23-1-handoff-upload-hook|T23-1]]、[[T23-2-hooks-test-cleanup|T23-2]]、[[T24-1-handoff-list-column|T24-1]]、[[T25-1-handoff-images-page|T25-1]]、[[T25-2-page-registration-prep|T25-2]]、[[T26-1-typecheck-playground-scripts|T26-1]]、[[T26-2-handoff-playground-pages|T26-2]]、[[T27-1-handoff-image-widget|T27-1]]、[[T28-1-handoff-gallery-widget|T28-1]]、[[T28-2-save-hint-alt-width|T28-2]]、[[T29-1-handoff-plugin-definition|T29-1]]、[[T30-1-handoff-admin-entry|T30-1]]、[[T30-2-heavy-import-test-timeout|T30-2]]、[[T31-1-handoff-e2e|T31-1]]、[[T32-1-cloudflare-deps|T32-1]]、[[T32-2-handoff-cloudflare|T32-2]]、[[T33-1-handoff-readme|T33-1]]、[[T34-1-publish-and-install-check|T34-1]])。
> - 対象の EmDash は 0.39.1(peer は `^0.39.0`)。2026-09-24 に 0.38.0 から変更した([[T01-2-emdash-0-39|T01-2]])。
> - 作業中に得た知見は [[docs/00-index|知見の索引]] から辿れる。

## 進め方のルール

### ブランチ

| ブランチ | 作り方 | 例 |
|---|---|---|
| フェーズブランチ | 前のフェーズを `develop` にマージしてから、`develop` から作る | `phase/2` |
| タスクブランチ | フェーズブランチから作る | `phase-2/t-11` |
| サブタスクブランチ | 予定外の作業が出たら、フェーズブランチから作る | `phase-0/t-01-1` |

- ブランチを作る前に、分岐元のコミットを確かめる。
- タスクの最終確認は `npm run verify`(build・lint・test)。通ったら、タスクブランチをフェーズブランチに `--no-ff` でマージする。
- フェーズのタスクがすべて終わったら、フェーズブランチでもう一度 `npm run verify` を実行する。通ったら `develop` に `--no-ff` でマージする。
- サブタスクが出たら、そのたびにノート `tasks/TNN-M-<slug>.md` を作り、この一覧(ウェーブの表・依存グラフ・全タスクの表)に追加する。
- main には直接コミットしない。`develop` には、フェーズブランチのマージだけで変更を入れる。

### 並列作業(worktree)

- チームメイトは、タスクごとに isolation: worktree で作られた worktree(`.claude/worktrees/`)で作業する。この worktree は `main` から作られる。そのため、分岐元を確かめてから、フェーズブランチを起点にタスクブランチを作る([[claude-code-worktree-isolation]])。
- 同時に進めるのは 2〜4 タスク(多くても 5)。変更するファイルが重ならないタスクだけを並べる。依存するタスクは、前のタスクがフェーズブランチにマージされてから着手する。
- 開発サーバーのポートは `4400 + タスク番号` にする。wrangler dev は `8700 + 番号`、inspector は `9300 + 番号`。SQLite と D1 のローカル状態は、worktree ごとに持つ。
- worktree ごとに `npm ci` で `node_modules` を作る([[npm-workspaces-nested-worktree]])。
- マージが終わった worktree は `git worktree remove` で消す。`git worktree list` で定期的に確かめる。
- `git stash` は worktree の間で共有される。チームメイトは使わない。

### そのほか

- 着手する前に、ローカルの変更を `git stash` などで退避する。2026-09-23 に、未追跡だった `mise.toml` を stash に退避した。同じ内容のファイルを [[T01-scaffold|T01]] でコミットしている。
- `git add` はパスを指定する(`-A` などで全体を追加しない)。
- タスクノートの `status` を `todo` → `doing` → `done` と更新する。
- スパイクのコードはコミットしない(`spikes/` は git 管理外)。結果はタスクノートの「結果」と `docs/` の知見ノートに、根拠レベル付きで書く。設計が変わる場合は、仕様書と関係するタスクも更新する。
- 作業中に得た知見や検証結果は、`docs/` に Obsidian 形式で書く。[[docs/00-index|知見の索引]] は、マージのときにリーダーが更新する。
- 管理画面の文言は、各部品のファイル内に ja / en の辞書として持つ。共有の辞書ファイルには追記しない(同時に編集して衝突するのを防ぐため)。
- `package.json` / `package-lock.json` を変更するタスクは、1 つのフェーズで 1 つに限る。重なる場合はサブタスクに分ける(`package-lock.json` の衝突を防ぐため)。

## 共通の完了条件

- `npm run verify` が通る。`build` は型チェックと playground のビルド、`lint` は oxlint と prettier、`test` は vitest。型チェックは、利用者のサイトの設定の代わりの 2 つの tsconfig(緩い・厳しい)でも `src` を検査する([[T04-1-consumer-typecheck|T04-1]])。
- 新しいコードには、実際の不具合で失敗しうる単体テストがある。
- 管理画面の文言は日本語と英語の両方があり、キーボードで操作できる。
- 仕様と違う実装にした場合は、仕様書を更新した。
- 得た知見は `docs/` に書いた。

## ウェーブ(同時に進められるタスクのまとまり)

| ウェーブ(フェーズ) | 並列数 | タスク |
|---|---|---|
| 0 | 2 | [[T01-scaffold\|T01]] リポジトリ雛形<br>[[T01-1-workflow-docs-index\|T01-1]] 運用ルールと知見の索引(サブタスク)<br>[[T01-2-emdash-0-39\|T01-2]] EmDash を 0.39.1 に(サブタスク)<br>[[T06-decision-trash-permission\|T06]] 決定: ゴミ箱の権限 |
| 1 | 4 | [[T02-playground\|T02]] playground 構築<br>[[T02-1-prettier-storage-capacity\|T02-1]] 生成物の prettier 除外と storage・容量の記述(サブタスク)<br>[[T03-shared-contracts\|T03]] 共有の型・スキーマ<br>[[T04-webp-utils\|T04]] WebP・data URL 処理<br>[[T05-spike-canvas-webp\|T05]] スパイク: canvas の WebP<br>[[T05-1-spec-browser-results\|T05-1]] T05 の結果を仕様書と T13 に反映(サブタスク) |
| 2 | 11 | [[T04-1-consumer-typecheck\|T04-1]] 利用者の tsc で src の型を通す(サブタスク)<br>[[T07-spike-git-dependency\|T07]] スパイク: git 依存<br>[[T07-1-spec-distribution\|T07-1]] T07 の結果を仕様書と後続タスクに反映(サブタスク)<br>[[T08-spike-route-body\|T08]] スパイク: body 上限<br>[[T08-1-spec-route-body\|T08-1]] T08 の結果を仕様書と後続タスクに反映(サブタスク)<br>[[T09-spike-query-count\|T09]] スパイク: クエリ数<br>[[T09-1-spec-locale-query-count\|T09-1]] T09 の結果を仕様書に反映(サブタスク)<br>[[T10-spike-after-save\|T10]] 調査: afterSave<br>[[T10-1-spec-d1-limits\|T10-1]] D1 の上限と T10 の結果を反映(サブタスク)<br>[[T11-server-validation\|T11]] サーバー検証ロジック<br>[[T11-1-handoff-server-results\|T11-1]] T11・T17 の結果を後続タスクに反映(サブタスク)<br>[[T12-input-decode\|T12]] 入力判定とデコード<br>[[T12-1-handoff-input-decode\|T12-1]] T12 の結果を後続タスクに反映(サブタスク)<br>[[T13-encode-search\|T13]] 画質探索・リサイズ<br>[[T14-admin-i18n-api\|T14]] 管理画面の文言と通信<br>[[T15-site-resolve\|T15]] resolveBase64Images<br>[[T16-reference-hook\|T16]] 参照側の保存 hook<br>[[T16-1-handoff-save-hook\|T16-1]] T16 の結果を後続タスクに反映(サブタスク)<br>[[T16-2-image-refs-batches\|T16-2]] imageRefs の getMany の分割を共通にする(サブタスク)<br>[[T17-admin-data-routes\|T17]] プレビュー・サムネイル取得ルート<br>[[T17-1-preview-limit-reason\|T17-1]] PREVIEW_MAX_IDS の理由を直す(サブタスク) |
| 3 | 9 | [[T18-upload-route\|T18]] アップロードルート<br>[[T18-1-handoff-upload-route\|T18-1]] T18 の結果を後続タスクに反映(サブタスク)<br>[[T18-2-invalid-target-message\|T18-2]] INVALID_TARGET の文言(サブタスク)<br>[[T19-image-entry-hook\|T19]] b64_images の保存 hook<br>[[T19-1-handoff-image-entry-hook\|T19-1]] T19 の結果を後続タスクに反映(サブタスク)<br>[[T20-owner-tracking\|T20]] 参照元の記録<br>[[T20-1-handoff-owner-tracking\|T20-1]] T20 の結果を後続タスクに反映(サブタスク)<br>[[T21-orphan-routes\|T21]] 未使用判定・画像管理ルート<br>[[T21-1-handoff-orphan-routes\|T21-1]] T21 の結果を後続タスクに反映(サブタスク)<br>[[T21-2-list-publish-status\|T21-2]] 一覧に公開の状態と参照元の件数(サブタスク)<br>[[T22-widget-parts\|T22]] widget 共通部品<br>[[T22-1-admin-css-test-helper\|T22-1]] CSS のクラスを確かめるテストの補助(サブタスク)<br>[[T22-2-handoff-widget-parts\|T22-2]] T22 の結果を後続タスクに反映(サブタスク)<br>[[T23-upload-hook\|T23]] アップロード処理フック<br>[[T23-1-handoff-upload-hook\|T23-1]] T23 の結果を後続タスクに反映(サブタスク)<br>[[T23-2-hooks-test-cleanup\|T23-2]] フックのテストの後片付け(サブタスク)<br>[[T24-list-column\|T24]] 一覧サムネイル列<br>[[T24-1-handoff-list-column\|T24-1]] T24 の結果を後続タスクに反映(サブタスク)<br>[[T25-images-page\|T25]] 画像管理ページ<br>[[T25-1-handoff-images-page\|T25-1]] T25 の結果を後続タスクに反映(サブタスク)<br>[[T25-2-page-registration-prep\|T25-2]] 画像管理ページの登録の準備(サブタスク)<br>[[T26-playground-pages\|T26]] playground のページ<br>[[T26-1-typecheck-playground-scripts\|T26-1]] playground のスクリプトの型チェック(サブタスク)<br>[[T26-2-handoff-playground-pages\|T26-2]] T26 の結果を後続タスクに反映(サブタスク) |
| 4 | 7 | [[T27-image-widget\|T27]] 単一画像 widget<br>[[T27-1-handoff-image-widget\|T27-1]] T27 の結果を後続タスクに反映(サブタスク)<br>[[T28-gallery-widget\|T28]] ギャラリー widget<br>[[T28-1-handoff-gallery-widget\|T28-1]] T28 の結果を後続タスクに反映(サブタスク)<br>[[T28-2-save-hint-alt-width\|T28-2]] 処理中の保存の案内と代替テキストの幅(サブタスク)<br>[[T29-plugin-definition\|T29]] プラグイン定義の組み立て<br>[[T29-1-handoff-plugin-definition\|T29-1]] T29 の結果を後続タスクに反映(サブタスク) |
| 5 | 2 | [[T30-admin-entry\|T30]] 管理画面エントリの組み立て<br>[[T30-1-handoff-admin-entry\|T30-1]] T30 の結果を後続タスクに反映(サブタスク) |
| 6 | 8 | [[T30-2-heavy-import-test-timeout\|T30-2]] 本物の管理画面を読むテストのタイムアウト(サブタスク)<br>[[T31-e2e\|T31]] E2E テスト<br>[[T31-1-handoff-e2e\|T31-1]] T31 の結果を反映(サブタスク)<br>[[T32-1-cloudflare-deps\|T32-1]] playground に Cloudflare 用の依存を入れる(サブタスク)<br>[[T32-cloudflare-check\|T32]] Cloudflare での確認<br>[[T32-2-handoff-cloudflare\|T32-2]] T32 の結果を README などに反映(サブタスク)<br>[[T33-readme\|T33]] README<br>[[T33-1-handoff-readme\|T33-1]] T33 の結果を後続タスクに反映(サブタスク) |
| 7 | 2 | [[T34-release\|T34]] v0.1.0 リリース<br>[[T34-1-publish-and-install-check\|T34-1]] GitHub への push と、GitHub の URL でのインストール(サブタスク) |

**クリティカルパス**(最も長い依存の連なり、8 段): [[T01-scaffold|T01]] → [[T03-shared-contracts|T03]] → [[T12-input-decode|T12]] → [[T23-upload-hook|T23]] → [[T27-image-widget|T27]] → [[T30-admin-entry|T30]] → [[T31-e2e|T31]] → [[T34-release|T34]]

> [!tip] 最優先は [[T03-shared-contracts|T03]](共有の型・スキーマ)
> 9 個のタスクが T03 の完了を直接待っている。フェーズ 1 では最初に着手し、小さく仕上げる。

## 依存グラフ

```mermaid
flowchart LR
    subgraph W0["ウェーブ 0"]
        direction TB
        T01["T01 リポジトリ雛形"]
        T01_1["T01-1 運用ルールと知見の索引"]
        T01_2["T01-2 EmDash を 0.39.1 に"]
        T06["T06 決定: ゴミ箱の権限"]
    end
    subgraph W1["ウェーブ 1"]
        direction TB
        T02["T02 playground 構築"]
        T02_1["T02-1 prettier 除外と storage・容量"]
        T03["T03 共有の型・スキーマ"]
        T04["T04 WebP・data URL 処理"]
        T05["T05 スパイク: canvas の WebP"]
        T05_1["T05-1 T05 の結果を反映"]
    end
    subgraph W2["ウェーブ 2"]
        direction TB
        T04_1["T04-1 利用者の tsc で型を通す"]
        T07["T07 スパイク: git 依存"]
        T07_1["T07-1 T07 の結果を反映"]
        T08["T08 スパイク: body 上限"]
        T08_1["T08-1 T08 の結果を反映"]
        T09["T09 スパイク: クエリ数"]
        T09_1["T09-1 T09 の結果を反映"]
        T10["T10 調査: afterSave"]
        T10_1["T10-1 D1 の上限と T10 の結果を反映"]
        T11["T11 サーバー検証ロジック"]
        T11_1["T11-1 T11・T17 の結果を反映"]
        T12["T12 入力判定とデコード"]
        T12_1["T12-1 T12 の結果を反映"]
        T13["T13 画質探索・リサイズ"]
        T14["T14 管理画面の文言と通信"]
        T15["T15 resolveBase64Images"]
        T16["T16 参照側の保存 hook"]
        T16_1["T16-1 T16 の結果を反映"]
        T16_2["T16-2 getMany の分割を共通に"]
        T17["T17 プレビュー・サムネイル取得ルート"]
        T17_1["T17-1 PREVIEW_MAX_IDS の理由"]
    end
    subgraph W3["ウェーブ 3"]
        direction TB
        T18["T18 アップロードルート"]
        T18_1["T18-1 T18 の結果を反映"]
        T18_2["T18-2 INVALID_TARGET の文言"]
        T19["T19 b64_images の保存 hook"]
        T19_1["T19-1 T19 の結果を反映"]
        T20["T20 参照元の記録"]
        T20_1["T20-1 T20 の結果を反映"]
        T21["T21 未使用判定・画像管理ルート"]
        T21_1["T21-1 T21 の結果を反映"]
        T21_2["T21-2 一覧に公開の状態と参照元の件数"]
        T22["T22 widget 共通部品"]
        T22_1["T22-1 CSS のクラスの確かめ方を共通に"]
        T22_2["T22-2 T22 の結果を反映"]
        T23["T23 アップロード処理フック"]
        T23_1["T23-1 T23 の結果を反映"]
        T23_2["T23-2 フックのテストの後片付け"]
        T24["T24 一覧サムネイル列"]
        T24_1["T24-1 T24 の結果を反映"]
        T25["T25 画像管理ページ"]
        T25_1["T25-1 T25 の結果を反映"]
        T25_2["T25-2 画像管理ページの登録の準備"]
        T26["T26 playground のページ"]
        T26_1["T26-1 スクリプトの型チェック"]
        T26_2["T26-2 T26 の結果を反映"]
    end
    subgraph W4["ウェーブ 4"]
        direction TB
        T27["T27 単一画像 widget"]
        T27_1["T27-1 T27 の結果を反映"]
        T28["T28 ギャラリー widget"]
        T28_1["T28-1 T28 の結果を反映"]
        T28_2["T28-2 処理中の案内と入力欄の幅"]
        T29["T29 プラグイン定義の組み立て"]
        T29_1["T29-1 T29 の結果を反映"]
    end
    subgraph W5["ウェーブ 5"]
        direction TB
        T30["T30 管理画面エントリの組み立て"]
        T30_1["T30-1 T30 の結果を反映"]
    end
    subgraph W6["ウェーブ 6"]
        direction TB
        T30_2["T30-2 テストのタイムアウト"]
        T31["T31 E2E テスト"]
        T31_1["T31-1 T31 の結果を反映"]
        T32_1["T32-1 Cloudflare 用の依存"]
        T32["T32 Cloudflare での確認"]
        T32_2["T32-2 T32 の結果を反映"]
        T33["T33 README"]
        T33_1["T33-1 T33 の結果を反映"]
    end
    subgraph W7["ウェーブ 7"]
        direction TB
        T34["T34 v0.1.0 リリース"]
        T34_1["T34-1 push と GitHub からのインストール"]
    end
    T01 --> T01_1
    T01 --> T01_2
    T06 -.-> T01_2
    T01 --> T02
    T02 --> T02_1
    T01 --> T03
    T01 --> T04
    T01 --> T05
    T05 --> T05_1
    T02 --> T07
    T02 --> T08
    T02 --> T09
    T09 --> T09_1
    T02 --> T10
    T10 --> T10_1
    T07 --> T04_1
    T13 --> T04_1
    T07 --> T07_1
    T04_1 --> T07_1
    T08 --> T08_1
    T17 --> T17_1
    T11 --> T11_1
    T17 --> T11_1
    T16 --> T16_1
    T12 --> T12_1
    T16 --> T16_2
    T17 --> T16_2
    T03 --> T11
    T04 --> T11
    T03 --> T12
    T03 --> T13
    T04 --> T13
    T05 -.-> T13
    T03 --> T14
    T03 --> T15
    T09 -.-> T15
    T03 --> T16
    T03 --> T17
    T11 --> T18
    T08 --> T18
    T18 --> T18_1
    T18 --> T18_2
    T11 --> T19
    T19 --> T19_1
    T20 --> T20_1
    T03 --> T20
    T10 --> T20
    T03 --> T21
    T06 --> T21
    T10 --> T21
    T21 --> T21_1
    T21 --> T21_2
    T14 --> T22
    T22 --> T22_1
    T22 --> T22_2
    T22_1 --> T22_2
    T12 --> T23
    T13 --> T23
    T14 --> T23
    T23 --> T23_1
    T23 --> T23_2
    T25 --> T23_2
    T14 --> T24
    T24 --> T24_1
    T14 --> T25
    T06 --> T25
    T25 --> T25_1
    T25_2 --> T25_1
    T25 --> T25_2
    T24 --> T25_2
    T02 --> T26
    T15 --> T26
    T26 --> T26_1
    T26 --> T26_2
    T27 --> T27_1
    T28 --> T28_1
    T28 --> T28_2
    T29 --> T29_1
    T30 --> T30_1
    T30 --> T30_2
    T31 --> T31_1
    T34 --> T34_1
    T30 --> T32_1
    T32_1 --> T32
    T33 --> T33_1
    T32 --> T32_2
    T33 --> T32_2
    T22 --> T27
    T23 --> T27
    T22 --> T28
    T23 --> T28
    T07 --> T29
    T16 --> T29
    T17 --> T29
    T18 --> T29
    T19 --> T29
    T20 --> T29
    T21 --> T29
    T24 --> T30
    T25 --> T30
    T27 --> T30
    T28 --> T30
    T26 --> T31
    T29 --> T31
    T30 --> T31
    T26 --> T32
    T29 --> T32
    T30 --> T32
    T29 --> T33
    T30 --> T33
    T31 --> T34
    T32 --> T34
    T33 --> T34
    classDef spike stroke-dasharray: 5 5
    classDef decision stroke-width:3px
    class T05,T07,T08,T09,T10 spike
    class T06 decision
    classDef subtask stroke-dasharray: 2 4
    class T01_1,T01_2,T02_1,T04_1,T05_1,T07_1,T08_1,T09_1,T10_1,T11_1,T12_1,T16_1,T16_2,T17_1,T18_1,T18_2,T19_1,T20_1,T21_1,T21_2,T22_1,T22_2,T23_1,T23_2,T24_1,T25_1,T25_2,T26_1,T26_2,T27_1,T28_1,T28_2,T29_1,T30_1,T30_2,T31_1,T32_1,T32_2,T33_1,T34_1 subtask
```

- 実線の矢印: 完了を待ってから着手する依存
- 点線の矢印: 結果を後で反映するだけで、着手はブロックしない依存
- 点線の枠: スパイク / 太い枠: 利用者が決めること / 細かい点線の枠: 予定外のサブタスク

## 全タスク

| ID | タスク | 種別 | ウェーブ | 依存 | 主な変更ファイル |
|---|---|---|---|---|---|
| [[T01-scaffold\|T01]] | リポジトリの雛形を作る | 実装 | 0 | — | `package.json`<br>`package-lock.json`<br>`playground/package.json`(仮)<br>ほか |
| [[T01-1-workflow-docs-index\|T01-1]] | 運用ルールの更新と知見の索引を作る(サブタスク) | ドキュメント | 0 | [[T01-scaffold\|T01]] | `tasks/00-index.md`<br>`docs/00-index.md`<br>`docs/claude-code-worktree-isolation.md`<br>`plans/base64-image-plugin-spec.md`(15 章) |
| [[T01-2-emdash-0-39\|T01-2]] | EmDash を 0.39.1 に上げる(サブタスク) | 実装 | 0 | [[T01-scaffold\|T01]] | `package.json`<br>`package-lock.json`<br>`playground/package.json`<br>`plans/base64-image-plugin-spec.md`(版)<br>ほか |
| [[T06-decision-trash-permission\|T06]] | 決定: 画像をゴミ箱に移動できる権限 | 決定 | 0 | — | `plans/base64-image-plugin-spec.md`(10・17 章)<br>このノートの「結果」 |
| [[T02-playground\|T02]] | playground(動作確認用サイト)を作る | 実装 | 1 | [[T01-scaffold\|T01]] | `playground/**` |
| [[T02-1-prettier-storage-capacity\|T02-1]] | playground の生成物を prettier から外し、storage と容量の記述を直す(サブタスク) | ドキュメント | 1 | [[T02-playground\|T02]] | `.prettierignore`<br>`plans/base64-image-plugin-spec.md`(2.3・5.4・18 章)<br>`tasks/T18-upload-route.md` |
| [[T03-shared-contracts\|T03]] | 共有の型・スキーマ・定数を定める | 実装 | 1 | [[T01-scaffold\|T01]] | `src/shared/constants.ts`<br>`src/shared/types.ts`<br>`src/shared/schema.ts`<br>ほか |
| [[T04-webp-utils\|T04]] | WebP と data URL の低レベル処理を作る | 実装 | 1 | [[T01-scaffold\|T01]] | `src/shared/webp.ts`<br>`src/shared/data-url.ts`<br>`tests/shared/webp.test.ts`<br>ほか |
| [[T05-spike-canvas-webp\|T05]] | スパイク: canvas の WebP サイズを比較する | スパイク | 1 | [[T01-scaffold\|T01]] | `spikes/canvas-webp/**`(使い捨て)<br>このノートの「結果」 |
| [[T05-1-spec-browser-results\|T05-1]] | T05 の結果を仕様書と T13 に反映する(サブタスク) | ドキュメント | 1 | [[T05-spike-canvas-webp\|T05]] | `plans/base64-image-plugin-spec.md`(6.3・16 章、付録 A)<br>`tasks/T13-encode-search.md` |
| [[T04-1-consumer-typecheck\|T04-1]] | 利用者のサイトの tsc で src の型が通るようにする(サブタスク) | 実装 | 2 | [[T07-spike-git-dependency\|T07]]、[[T13-encode-search\|T13]] | `src/shared/data-url.ts`<br>`src/shared/pipeline.ts`<br>`tsconfig.consumer-loose.json`<br>`tsconfig.consumer-strict.json`<br>`package.json`(typecheck)<br>ほか |
| [[T07-spike-git-dependency\|T07]] | スパイク: git 依存 + TS ソースで読み込めるか確かめる | スパイク | 2 | [[T02-playground\|T02]] | `spikes/git-dependency/**`(使い捨て)<br>このノートの「結果」 |
| [[T07-1-spec-distribution\|T07-1]] | T07 の結果(配布・npm 12・利用者側の制約)を仕様書と後続タスクに反映する(サブタスク) | ドキュメント | 2 | [[T07-spike-git-dependency\|T07]]、[[T04-1-consumer-typecheck\|T04-1]] | `plans/base64-image-plugin-spec.md`(14・16・18 章)<br>`tasks/T29`・`T33`・`T34` |
| [[T08-spike-route-body\|T08]] | スパイク: プラグインのルートの body 上限を確かめる | スパイク | 2 | [[T02-playground\|T02]] | `spikes/route-body/**`(使い捨て)<br>このノートの「結果」 |
| [[T08-1-spec-route-body\|T08-1]] | T08 の結果(ルートの body 上限)を仕様書と後続タスクに反映する(サブタスク) | ドキュメント | 2 | [[T08-spike-route-body\|T08]] | `plans/base64-image-plugin-spec.md`(2.2・16・20 章、付録 B)<br>`tasks/T18`・`T32` |
| [[T09-spike-query-count\|T09]] | スパイク: 画像の解決にかかるクエリ数を測る | スパイク | 2 | [[T02-playground\|T02]] | `spikes/query-count/**`(使い捨て)<br>このノートの「結果」 |
| [[T09-1-spec-locale-query-count\|T09-1]] | T09 の結果を仕様書に反映する(16 章・5.2 のロケール)(サブタスク) | ドキュメント | 2 | [[T09-spike-query-count\|T09]] | `plans/base64-image-plugin-spec.md`(5.2・16 章)<br>`docs/astro-dev-background-for-agents.md` |
| [[T10-spike-after-save\|T10]] | 調査: afterSave に渡される内容を確かめる | スパイク | 2 | [[T02-playground\|T02]] | `spikes/after-save/**`(使い捨て)<br>このノートの「結果」 |
| [[T10-1-spec-d1-limits\|T10-1]] | D1 のクエリ数の上限を直し、T10 の結果を後続タスクに反映する(サブタスク) | ドキュメント | 2 | [[T10-spike-after-save\|T10]] | `plans/base64-image-plugin-spec.md`(2.2・7・9・18 章)<br>`tasks/T18〜T21`<br>`docs/cloudflare-workers-free-d1-limits.md` |
| [[T11-server-validation\|T11]] | サーバー側の検証ロジックを作る | 実装 | 2 | [[T03-shared-contracts\|T03]]、[[T04-webp-utils\|T04]] | `src/server/validate.ts`<br>`tests/server/validate.test.ts` |
| [[T11-1-handoff-server-results\|T11-1]] | T11・T17 の結果を後続タスクのノートに反映する(サブタスク) | ドキュメント | 2 | [[T11-server-validation\|T11]]、[[T17-admin-data-routes\|T17]] | `tasks/T18`・`T19`・`T21`・`T24`・`T29`・`T32` |
| [[T12-input-decode\|T12]] | 入力画像の判定とデコードを作る | 実装 | 2 | [[T03-shared-contracts\|T03]] | `src/client/input.ts`<br>`tests/client/input.test.ts` |
| [[T12-1-handoff-input-decode\|T12-1]] | T12 の結果(入力画像の判定とデコード)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 2 | [[T12-input-decode\|T12]] | `tasks/T23`・`T27`・`T28`・`T31` |
| [[T13-encode-search\|T13]] | リサイズ・画質探索・サムネイル生成を作る | 実装 | 2 | [[T03-shared-contracts\|T03]]、[[T04-webp-utils\|T04]] | `src/client/encode.ts`<br>`src/client/thumbnail.ts`<br>`tests/client/encode.test.ts` |
| [[T14-admin-i18n-api\|T14]] | 管理画面の文言(i18n)と API クライアントを作る | 実装 | 2 | [[T03-shared-contracts\|T03]] | `src/client/i18n.ts`<br>`src/client/error-messages.ts`<br>`src/client/api.ts`<br>ほか |
| [[T15-site-resolve\|T15]] | サイト側の resolveBase64Images を作る | 実装 | 2 | [[T03-shared-contracts\|T03]] | `src/site/resolve.ts`<br>`src/astro.ts`<br>`tests/site/resolve.test.ts` |
| [[T16-reference-hook\|T16]] | 参照を持つコレクションの保存 hook(検証)を作る | 実装 | 2 | [[T03-shared-contracts\|T03]] | `src/server/hooks/references.ts`<br>`tests/server/references.test.ts` |
| [[T16-1-handoff-save-hook\|T16-1]] | T16 の結果(保存 hook の登録と seed の画像)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 2 | [[T16-reference-hook\|T16]] | `tasks/T19`・`T26`〜`T29`・`T31`<br>`plans/base64-image-plugin-spec.md`(19 章) |
| [[T16-2-image-refs-batches\|T16-2]] | imageRefs の getMany を分けて呼ぶ処理を共通にする(サブタスク) | 実装 | 2 | [[T16-reference-hook\|T16]]、[[T17-admin-data-routes\|T17]] | `src/server/image-refs.ts`<br>`src/server/routes/admin-data.ts`<br>`src/server/hooks/references.ts`<br>`tests/server/image-refs.test.ts`<br>ほか |
| [[T17-admin-data-routes\|T17]] | 管理画面用のデータ取得ルートを作る | 実装 | 2 | [[T03-shared-contracts\|T03]] | `src/server/routes/admin-data.ts`<br>`tests/server/admin-data.test.ts` |
| [[T17-1-preview-limit-reason\|T17-1]] | PREVIEW_MAX_IDS の理由を T17 の実測に合わせて直す(サブタスク) | ドキュメント | 2 | [[T17-admin-data-routes\|T17]] | `src/shared/constants.ts`(コメント)<br>`docs/emdash-plugin-content-api-constraints.md`<br>`tasks/T03`・`T14` |
| [[T18-upload-route\|T18]] | アップロード用ルートを作る | 実装 | 3 | [[T11-server-validation\|T11]]、[[T08-spike-route-body\|T08]] | `src/server/routes/upload.ts`<br>`tests/server/upload.test.ts` |
| [[T18-1-handoff-upload-route\|T18-1]] | T18 の結果(アップロードのルート)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T18-upload-route\|T18]] | `tasks/T25`・`T27`〜`T29`・`T32`<br>`plans/base64-image-plugin-spec.md`(19 章) |
| [[T18-2-invalid-target-message\|T18-2]] | INVALID_TARGET の文言を、エントリの言語がサイトに無いときにも合うようにする(サブタスク) | 実装 | 3 | [[T18-upload-route\|T18]]、[[T14-admin-i18n-api\|T14]] | `src/client/error-messages.ts`<br>`tests/client/api.test.ts` |
| [[T19-image-entry-hook\|T19]] | b64_images の保存 hook(検証)を作る | 実装 | 3 | [[T11-server-validation\|T11]] | `src/server/hooks/image-entry.ts`<br>`tests/server/image-entry.test.ts` |
| [[T19-1-handoff-image-entry-hook\|T19-1]] | T19 の結果(b64_images の保存 hook)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T19-image-entry-hook\|T19]] | `tasks/T25`・`T31`・`T32`・`T33` |
| [[T20-owner-tracking\|T20]] | 参照元の記録(afterSave)を作る | 実装 | 3 | [[T03-shared-contracts\|T03]]、[[T10-spike-after-save\|T10]] | `src/server/hooks/owners.ts`<br>`tests/server/owners.test.ts` |
| [[T20-1-handoff-owner-tracking\|T20-1]] | T20 の結果(参照元の記録)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T20-owner-tracking\|T20]] | `tasks/T21`・`T29`・`T31`・`T32` |
| [[T21-orphan-routes\|T21]] | 未使用画像の判定と画像管理ルートを作る | 実装 | 3 | [[T03-shared-contracts\|T03]]、[[T06-decision-trash-permission\|T06]]、[[T10-spike-after-save\|T10]] | `src/server/orphans.ts`<br>`src/server/routes/images-admin.ts`<br>`src/server/hooks/image-deleted.ts`<br>ほか |
| [[T21-1-handoff-orphan-routes\|T21-1]] | T21 の結果(画像管理のルート)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T21-orphan-routes\|T21]] | `tasks/T25`・`T29`・`T32`<br>`plans/base64-image-plugin-spec.md`(19 章)<br>`playground/README.md` |
| [[T21-2-list-publish-status\|T21-2]] | 画像管理の一覧に、画像エントリの公開の状態と参照元の全体の件数を足す(サブタスク) | 実装 | 3 | [[T21-orphan-routes\|T21]] | `src/shared/schema.ts`<br>`src/server/orphans.ts`<br>`tests/server/orphans.test.ts`<br>ほか |
| [[T22-widget-parts\|T22]] | widget 共通の UI 部品を作る | 実装 | 3 | [[T14-admin-i18n-api\|T14]] | `src/admin/parts/**`<br>`tests/admin/parts.test.tsx` |
| [[T22-1-admin-css-test-helper\|T22-1]] | 管理画面の CSS にクラスがあるかを確かめるテストの補助を共通にする(サブタスク) | 実装 | 3 | [[T22-widget-parts\|T22]] | `tests/admin/admin-css.ts`<br>`tests/admin/admin-css.test.ts`<br>`tests/admin/parts.test.tsx`<br>ほか |
| [[T22-2-handoff-widget-parts\|T22-2]] | T22 の結果(widget 共通の UI 部品)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T22-widget-parts\|T22]]、[[T22-1-admin-css-test-helper\|T22-1]] | `tasks/T24`・`T25`・`T27`・`T28`・`T31` |
| [[T23-upload-hook\|T23]] | アップロード処理の React フックを作る | 実装 | 3 | [[T12-input-decode\|T12]]、[[T13-encode-search\|T13]]、[[T14-admin-i18n-api\|T14]] | `src/admin/hooks/**`<br>`tests/admin/hooks.test.ts` |
| [[T23-1-handoff-upload-hook\|T23-1]] | T23 の結果(アップロード処理の React フック)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T23-upload-hook\|T23]] | `tasks/T27`・`T28`・`T31` |
| [[T23-2-hooks-test-cleanup\|T23-2]] | フックのテストの afterEach で、投げる前に描画を片付ける(サブタスク) | 実装 | 3 | [[T23-upload-hook\|T23]]、[[T25-images-page\|T25]] | `tests/admin/hooks.test.ts`<br>`docs/react-hook-testing-pitfalls.md` |
| [[T24-list-column\|T24]] | コンテンツ一覧のサムネイル列を作る | 実装 | 3 | [[T14-admin-i18n-api\|T14]] | `src/admin/ThumbnailColumn.tsx`<br>`tests/admin/ThumbnailColumn.test.tsx` |
| [[T24-1-handoff-list-column\|T24-1]] | T24 の結果(コンテンツ一覧のサムネイル列)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T24-list-column\|T24]] | `tasks/T29`〜`T31` |
| [[T25-images-page\|T25]] | 画像管理ページを作る | 実装 | 3 | [[T14-admin-i18n-api\|T14]]、[[T06-decision-trash-permission\|T06]] | `src/admin/ImagesPage.tsx`<br>`tests/admin/ImagesPage.test.tsx` |
| [[T25-1-handoff-images-page\|T25-1]] | T25 の結果(画像管理ページ)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T25-images-page\|T25]]、[[T25-2-page-registration-prep\|T25-2]] | `tasks/T29`〜`T31`・`T33`<br>`plans/base64-image-plugin-spec.md`(19 章)<br>`docs/test-lint-setup.md` |
| [[T25-2-page-registration-prep\|T25-2]] | 画像管理ページを、一覧の列と登録(T29・T30)につなぐ準備をする(サブタスク) | 実装 | 3 | [[T25-images-page\|T25]]、[[T24-list-column\|T24]] | `src/shared/constants.ts`(`IMAGES_PAGE`)<br>`src/admin/ImagesPage.tsx`<br>`tests/admin/ImagesPage.test.tsx`<br>ほか |
| [[T26-playground-pages\|T26]] | playground に E2E 用のページとデータを用意する | 実装 | 3 | [[T02-playground\|T02]]、[[T15-site-resolve\|T15]] | `playground/src/pages/**`<br>`playground/seed/**`<br>`e2e/fixtures/**` |
| [[T26-1-typecheck-playground-scripts\|T26-1]] | playground のスクリプトも npm run typecheck で検査する(サブタスク) | 実装 | 3 | [[T26-playground-pages\|T26]] | `tsconfig.json`(`include`)<br>`docs/test-lint-setup.md`<br>ほか |
| [[T26-2-handoff-playground-pages\|T26-2]] | T26 の結果(playground のページと E2E の入力画像)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 3 | [[T26-playground-pages\|T26]] | `tasks/T29`・`T31`〜`T33` |
| [[T27-image-widget\|T27]] | 単一画像の widget を作る | 実装 | 4 | [[T22-widget-parts\|T22]]、[[T23-upload-hook\|T23]] | `src/admin/ImageField.tsx`<br>`tests/admin/ImageField.test.tsx` |
| [[T27-1-handoff-image-widget\|T27-1]] | T27 の結果(単一画像の widget)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 4 | [[T27-image-widget\|T27]] | `tasks/T23`・`T30`・`T31`<br>`plans/base64-image-plugin-spec.md`(19 章) |
| [[T28-gallery-widget\|T28]] | ギャラリーの widget を作る | 実装 | 4 | [[T22-widget-parts\|T22]]、[[T23-upload-hook\|T23]] | `src/admin/GalleryField.tsx`<br>`tests/admin/GalleryField.test.tsx` |
| [[T28-1-handoff-gallery-widget\|T28-1]] | T28 の結果(ギャラリーの widget)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 4 | [[T28-gallery-widget\|T28]] | `tasks/T30`・`T31`・`T33` |
| [[T28-2-save-hint-alt-width\|T28-2]] | 処理中の保存の案内と、代替テキストの入力欄の幅を直す(T22 の部品。サブタスク) | 実装 | 4 | [[T28-gallery-widget\|T28]] | `src/admin/parts/UploadProgress.tsx`<br>`src/admin/parts/AltTextInput.tsx`<br>`tests/admin/parts.test.tsx`<br>ほか |
| [[T29-plugin-definition\|T29]] | プラグイン定義(src/index.ts)を組み立てる | 実装 | 4 | [[T07-spike-git-dependency\|T07]]、[[T16-reference-hook\|T16]]、[[T17-admin-data-routes\|T17]]、[[T18-upload-route\|T18]]、[[T19-image-entry-hook\|T19]]、[[T20-owner-tracking\|T20]]、[[T21-orphan-routes\|T21]] | `src/index.ts`<br>`src/server/plugin.ts` |
| [[T29-1-handoff-plugin-definition\|T29-1]] | T29 の結果(プラグイン定義)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 4 | [[T29-plugin-definition\|T29]] | `tasks/T30`・`T32`・`T33`<br>`plans/base64-image-plugin-spec.md`(18 章)<br>`docs/emdash-dependency-versions.md` |
| [[T30-admin-entry\|T30]] | 管理画面のエントリ(src/admin.tsx)を組み立てる | 実装 | 5 | [[T24-list-column\|T24]]、[[T25-images-page\|T25]]、[[T27-image-widget\|T27]]、[[T28-gallery-widget\|T28]] | `src/admin.tsx` |
| [[T30-1-handoff-admin-entry\|T30-1]] | T30 の結果(管理画面の入口)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 5 | [[T30-admin-entry\|T30]] | `tasks/T31`〜`T33` |
| [[T30-2-heavy-import-test-timeout\|T30-2]] | 本物の管理画面のモジュールを読むテストのタイムアウトを延ばす(サブタスク) | テスト | 6 | [[T30-admin-entry\|T30]] | `tests/admin/admin-entry.test.tsx`<br>`tests/admin/ImagesPage.test.tsx` |
| [[T31-e2e\|T31]] | E2E テストを作る | テスト | 6 | [[T26-playground-pages\|T26]]、[[T29-plugin-definition\|T29]]、[[T30-admin-entry\|T30]] | `e2e/**`<br>`playwright.config.ts` |
| [[T31-1-handoff-e2e\|T31-1]] | T31 の結果(E2E)を既存の知見ノート・README・後続タスクに反映する(サブタスク) | ドキュメント | 6 | [[T31-e2e\|T31]] | `docs/emdash-admin-console-noise.md` ほか 2 つ<br>`README.md`<br>`tasks/T34` |
| [[T32-1-cloudflare-deps\|T32-1]] | playground に Cloudflare 用の依存を入れる(サブタスク) | 環境 | 6 | [[T30-admin-entry\|T30]] | `playground/package.json`<br>`package-lock.json`<br>`docs/emdash-dependency-versions.md` ほか |
| [[T32-cloudflare-check\|T32]] | Cloudflare(wrangler dev + D1)で動作を確認する | テスト | 6 | [[T26-playground-pages\|T26]]、[[T29-plugin-definition\|T29]]、[[T30-admin-entry\|T30]] | `playground/wrangler.jsonc`<br>`playground/astro.config.cloudflare.mjs`<br>`playground/src/worker.ts`<br>このノートの「結果」 |
| [[T32-2-handoff-cloudflare\|T32-2]] | T32 の結果(Cloudflare)を README と既存の知見ノートに反映する(サブタスク) | ドキュメント | 6 | [[T32-cloudflare-check\|T32]]、[[T33-readme\|T33]] | `README.md`<br>`docs/cloudflare-workers-free-d1-limits.md`<br>`docs/emdash-after-save-payload.md` |
| [[T33-readme\|T33]] | README と導入手順を書く | ドキュメント | 6 | [[T29-plugin-definition\|T29]]、[[T30-admin-entry\|T30]] | `README.md` |
| [[T33-1-handoff-readme\|T33-1]] | T33 の結果(README)を後続タスクのノートに反映する(サブタスク) | ドキュメント | 6 | [[T33-readme\|T33]] | `tasks/T34` |
| [[T34-release\|T34]] | v0.1.0 をリリースする | リリース | 7 | [[T31-e2e\|T31]]、[[T32-cloudflare-check\|T32]]、[[T33-readme\|T33]] | `package.json`(version)<br>`src/server/plugin.ts`(PLUGIN_VERSION)<br>`tests/package-exports.test.ts`<br>`plans/base64-image-plugin-spec.md`(status) |
| [[T34-1-publish-and-install-check\|T34-1]] | v0.1.0 を GitHub に push し、GitHub の URL でインストールして確かめる(サブタスク) | リリース | 7 | [[T34-release\|T34]] | `README.md`(インストールの節) |
| [[T35-emdash-1-7\|T35]] | EmDash 1.7.0 に対応する(v0.2.0) | 実装 | 8 | [[T34-release\|T34]] | `package.json`<br>`playground/package.json`<br>`e2e/**`<br>`tests/admin/*`<br>`README.md`<br>`plans/base64-image-plugin-spec.md` ほか |
| [[T36-emdash-1-8\|T36]] | EmDash 1.8.0 に対応する(v0.3.0) | 実装 | 9 | [[T35-emdash-1-7\|T35]] | `package.json`<br>`playground/package.json`<br>`src/server/plugin.ts`<br>`tests/admin/admin-css.test.ts`<br>`README.md`<br>`plans/base64-image-plugin-spec.md` ほか |

## 状態の一覧(Dataview プラグインがある場合)

```dataview
TABLE WITHOUT ID file.link AS タスク, title AS 内容, type AS 種別, wave AS ウェーブ, status AS 状態
FROM "tasks"
WHERE id
SORT wave ASC, id ASC
```
