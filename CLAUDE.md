# めんせきランド（小4 算数「面積のくらべ方と表し方」）（syo4-mennsekinokurabekatatoarawasikata）

学級ポータルの一部。種類: **math**／app_id: `menseki4`（5年「図形の面積」の `menseki` とは別）。単元: 東京書籍 新しい算数4下「12. 面積のくらべ方と表し方」。
設計の根拠・紙のテストとの対応表・紙との差は `docs/DESIGN.md`。

## このアプリだけのこと
- 問題は `src/lib/problems.ts`（33項目のジェネレーター）で作り、**練習・本番テスト・実力の階段・ボス戦のすべてが `QuestionRound` で解く**。
  答え方は問題の `steps` に並べる: 数（num）・選ぶ（choice）・□に入れる（fill: 式 `□×□`・表）・方眼に形をつくる（cells）・グラフに点をうつ（plot）。
  新しい項目は ①`constants.ts` の MODULES にレベルを足す ②`problems.ts` にジェネレーターを足して `GENERATORS` に登録
  ③`testConfig.ts`（テストに出すなら）か `trialConfig.ts` の `EXTRA_SKILLS` に足す。
- **カードで組み立てる答え方（`build`）**: 公式（ことば）と面積の単位は、カードを置いて答える（`StepViews.tsx` の `BuildView`）。
  `accept` に同じ意味の別の書き方を全部入れ、`diagnose` でまちがいに声かけ、`scaffold` に「選ぶ」形を持たせる。
  足場は 練習で2回まちがえたら出す（習熟度満タンなら出さない）。本番テスト・実力の階段（`testMode`）では出さない。ボス戦（`chooseMode`）は最初から「選ぶ」形。
- 図は `src/lib/shapes.ts`（長さの単位の座標の多角形・方眼のマス）。寸法の文字は辺の長さから自動で書く。
  `figArea` を入れると、`npm run verify` が図から面積を出し直して照合する。
- **記録の名前（skillId）＝レベルID。** `grid-*` `formula-*` `unit-*` `calc-*` `side-*` `comp-*` `change-*` `eh-*`（＋ `mock-*` `boss-*`）。
  名前を変えたら学級ポータルのカタログも作り直す（`npm run catalog > ../learning-app-kit/src/catalog/menseki4.ts`、誤概念は `scripts/export-catalog.ts` に手で書く）。
- 本番テストは紙のテスト（新学社 4年東 下巻）と同じ大問・配点（表100・裏50・いかそう参考）。localStorage のキーは `menseki4_*`。
- 共通ファイル（`useAdaptive.ts` など）はここで直さない。
- **動画・画像などの大きな素材は、このアプリの `public/` に入れない**（2026-11-05）。共通置き場 `onokomachi/learning-media`（`https://learning-media-snowy.vercel.app`）に置き、`src/lib/media.ts` の `media('/videos/…')` で読む。
  `public/` に入れると、直すたびのデプロイで同じ動画が丸ごと保存され、Vercel の Deployment Storage（10GB）を使いきる。置き場のファイルは上書きしない（新しい名前で足す）。

- **テーマ（背景）の世界観と、内部IDの対応**（2026-11-21。街あかりとヒーローの世界。ボスは「超翔神（ちょうしょうしん）」＝空をとぶヒーロー猫）：ノーマル `light`／マトリックス `dark`（最初から）→ 25% 極光 `aurora`（既存。オーロラ）→ 50% まどあかりの街 `sakura`（`CityWindowsBackground`。プログラムで描く）→ 75% ヒーローコミック `inferno`（`ComicVideoBackground`。動画）→ 100% 超翔神 `tenkuu`（`ChoushoBackground`。ボス戦の待機動画＋演出）。
  **内部ID（`settingsStore` の Theme・保存データ・CSS の `body[data-theme]`）は変えない**。表示名・見た目・色（`index.css` のトークン）・背景コンポーネントだけを入れかえた。ボス戦は `inferno`（ヒーローコミック）の解放で挑戦できる（`Hub.tsx`・`BossBattleModule.tsx`）。
  動画は共通の置き場 `learning-media` の `videos/menseki4/{boss,theme}/`（`boss`＝待機 idle・こうげき attack-normal・ため攻撃 attack-special・poster、`theme`＝loop・poster）。480p・20fps・mp4＋webm。**置き場のファイルは上書きしない**（変えるときは新しい名前で足す）。
  `ThemeVideo`（動画レイヤー）・`canvasLoop`（canvas を約30fps で動かす共通の部品）・`ChoushoName`（「超翔」にふりがな）は `src/components/ui/`。背景を足す・直すときは、その3つを使う（動画は無音・タブが裏なら止める・「動きを減らす」では静止画）。

## 確かめ方
- `npm run check`（学級ポータルのルール点検・型チェック・問題の機械検査・ビルド）
- 共通ファイルを kit の版にそろえる: `npx learning-app-kit-platform fix`
- 画面の確認は `VITE_E2E=1 npm run dev` で開くと、いま出している問題が `window.__menseki4Q` に出る（自動テスト用。本番ビルドには入らない）。

<!-- platform:begin（learning-app-kit が配る。手で書きかえない。直すときは kit の platform/CLAUDE.common.md） -->
## 学級ポータル共通のルール（learning-app-kit が配る。ここは手で書きかえない）

このリポジトリは、複数のアプリがつながった1つの仕組み（学級ポータル）の一部です。
1つのアプリだけを見て直すと、ほかのアプリ・先生用画面（PRISM）・データベースとずれます。

- **構成**: `learning-app-kit`（共通部品・記録の送信・カタログ・実力の階段）／単元アプリ（算数・国語）／
  `class-portal-teacher`（PRISM・先生用）／`class-portal-kids`（子ども用ハブ）／Supabase `gakkyu-portal`／
  `onokomachi-master-DB`（知識集）。
- **始めと終わり**: 作業の前に kb スキルで関係する知見を引く。直したこと・分かったことは最後に kb save で残す。
- **作業の分けかた**: 計画・点検・判断・PR とマージは Opus、実装は Sonnet（effort high）のサブエージェント、読むだけの調査・要約・機械的な作業は Haiku に分ける（kb の `decisions/three-model-orchestration-opus-sonnet-haiku.md`）。
- **共通ファイルは、このリポジトリで直さない。** どれが共通ファイルかは `npm run platform` が教える。
  直すときは learning-app-kit の `platform/families/<種類>/files/` を直して kit の版を上げ、
  各アプリで kit を上げてから `npx learning-app-kit-platform fix` で配る（1つのアプリだけ直すと、直しが届かない）。
- **記録の名前（skillId）はカタログの skill_id と同じ文字列にする。** レベルIDがすでに `compare-basic` なら、
  前に何かを足さない。問題・レベルを足したり名前を変えたりしたら、カタログを作り直して kit に入れる（portal-connect スキル）。
- **送る記録の形・データベースの表・PRISM の画面に関わる変更**は、関係するリポジトリを全部つないだセッションで行う。
  単体のセッションで気づいたら、直さずに PR とユーザーへの報告に「全体セッションで直すこと」として書く。
- **1人ぶんの記録（`learning_event`）を毎回ぜんぶ読む作りにしない。** 集計ずみの表（`learning_daily`・`skill_state` など）か、保存した結果を読む。
  サーバの関数・view・アプリを足したら、1人ぶんを読む量を測る（portal-connect スキルの Step 5）。読みすぎるとメモリ不足で全アプリが止まる（kb の `bugs/supabase-free-tier-memory-thrash-scattered-rows.md`）。
- **読む・送る・計算する量を、使う人と場面で段に分ける。** 子どもの画面は軽い値（スタミナ・回数）だけ、くわしい中身は先生の画面だけが読む。
  対戦・部屋づくりなど授業中に集中する操作で、セーブを丸ごと送らない・サーバで読まない（要る数項目だけ渡す）。
  重い計算は変わった子だけ・間をあけ、見る人が来たときにその場で直す。子どもの操作は通信の返事を待たせない（kb の `patterns/tiered-reads-light-for-kids-deep-for-teacher.md`）。
- **学習の記録は kit が約30秒ごとにまとめて送る。** 3秒に戻さない。答えた直後にサーバの値を読む・使う所（スタミナ・きょうの分・出撃）を足すときは、
  先に `flushPendingSync()` を待つ。解く画面を閉じたときも呼ぶ（kb の `patterns/portal-traffic-saving-map-kit-rules.md`）。
- **kit はコミットのSHAで固定している。** 上げるときは `npx learning-app-kit-platform update` → `npm run check`。
- **新しいアプリは、作りはじめに `npx learning-app-kit-platform init <種類>`**（math / kokugo / portal / standalone）。
  CLAUDE.md・共通ファイル・CI・build 前の点検がそろう。そのあと CLAUDE.md の上の段にアプリだけのことを書く。
- 子どもの氏名は扱わない（出席番号だけ）。APIキー・トークン・パスワードはファイルにも知識集にも書かない。
- **終わる前に `npm run check` を通す**（このルールの点検 `npm run platform` も入っている）。
- PR の本文に「ほかのアプリ・PRISM・データベースへの影響」を1行書く（無ければ「なし」）。
- 毎週月曜の朝、各アプリの CI が kit を最新に上げ、`npm run check` が通れば main に自動で反映する（Vercel が本番に出す。持ち主の操作は要らない）。
  失敗のメールが来たら（kit の変更でアプリが通らない／CI の設定が変わる更新）、全体セッションで直す。
  kit の変更は、全アプリに月曜の朝いっせいに届く。kit の PR では「ほかのアプリへの影響」を必ず書く。
- Vercel の build の前にもこの点検が走る（`prebuild`）。ずれたままでは本番に出ない。
<!-- platform:end -->
