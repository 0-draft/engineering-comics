# 開発

[English](development.md) | **日本語**

Node 24 以上と pnpm が必要。

```sh
pnpm install
pnpm dev            # http://localhost:4321/engineering-comics/
pnpm build          # プレート、サムネイル、dist/ に静的サイト
pnpm validate:data  # スキーマ、画像サイズ、領域の範囲、ライセンスの規則
pnpm test           # ユニットテスト (Vitest)
pnpm test:e2e       # ビルド済みサイトに Playwright + axe、デスクトップとモバイル
pnpm lint && pnpm lint:md && pnpm check
```

push と pull request のたびに、Biome、markdownlint、`astro check`、Vitest、データ整合性チェック、ビルド、Playwright + axe、内部リンクチェック、actionlint、zizmor、依存関係の監査を走らせ、通れば `main` を GitHub Pages にデプロイする。CodeQL と外部リンクの全件チェックは毎週走る。pull request には誤訳、ライセンスの扱いの誤り、事実の誤りを見る Claude のレビューが付き、Dependabot が npm パッケージと Actions を最新に保つ。

## 作品の追加

1. そのサイトのライセンスが改変を認めているか確認する。対象は `src/data/sites.json` で `"tier": "translated"` のサイトだけ。
2. 原画を `public/comics/<slug>.png` に保存する。配信元に 2x の画像があればそちらを使う。
3. 描き文字をおおまかに枠で囲み、`pnpm measure public/comics/<slug>.png x,y,w,h ...` でインクにぴったり合わせる。
4. `src/data/comics/<slug>.json` を書き、`pnpm plates <slug>` を実行して `public/plates/<slug>.png` を目で確認する。
5. チェックを走らせる。日本語がデスクトップかモバイルで枠からはみ出すと E2E テストが落ちる。

## 描き文字の作り方

```mermaid
flowchart LR
  A["原画<br/>public/comics/"] --> B["plates.ts<br/>描き文字を消し、絵を残す"]
  D["領域<br/>枠・英語・日本語"] --> B
  B --> C["クリーンプレート"]
  C --> E["ComicStage.astro<br/>日本語を文字として重ねる"]
  D --> E
```

1. `src/data/comics/<slug>.json` に、作品の描き文字を領域ごとに記録する。画像内の枠、原文そのまま、手で改行を入れた日本語の 3 つ。
2. `scripts/plates.ts` が原画のコピーから描き文字を消す。枠に完全に収まるインクの線は描き文字として消し、枠からはみ出す線 (吹き出しの輪郭、しっぽ、フローチャートの菱形など) は絵として残す。薄いアンチエイリアスも消すが、残した線のすぐ隣には手を付けない。
3. `src/components/ComicStage.astro` が、プレートの上に日本語を文字として重ねる。位置は割合、大きさはコンテナクエリ単位で指定しているので、画像と一緒に拡大縮小してもくっきりしたままで、検索も選択もでき、スクリーンリーダーでも読める。

<img src="./compare-xkcd-1172-workflow.png" alt="xkcd 1172「Workflow」。左が原画、右が日本語版" width="100%" />

*「Workflow」Randall Munroe 作、[xkcd.com/1172](https://xkcd.com/1172/)、CC BY-NC 2.5。右は wtfe2 による日本語の翻案で、ライセンスは原作と同じ。*
