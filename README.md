# Drop Box

天使の女の子が箱を積み上げていく、縦画面向けのシンプルなブラウザゲーム企画です。

## Project Layout

```text
docs/
  requirements.md              # 今回のゲーム固有の要件定義
  game-concept.md              # 世界観、テーマ、未決定アイデア
  art-direction.md             # キャラクター、背景、UIのアート方針
  technical-plan.md            # 技術スタック、実装方針、将来拡張
  design/
    gameplay-loop.md           # コアループ、難易度、判定の設計
  templates/
    ai-project-requirements-template.md
public/
  assets/
    characters/
    environment/
    ui/
    audio/
src/
```

## Current Direction

- 2Dブラウザゲームとして制作する。
- Phaser + TypeScript + Vite を第一候補にする。
- スマホ縦画面で遊びやすいワンボタン操作を中心にする。
- まずはローカルのベストスコア保存までをMVPにする。
- オンラインランキング、広告、アプリ化は後続フェーズで検討する。

## Development

```bash
npm install
npm run dev
npm run build
```

現在のプロトタイプでは、タイトル画面、クリックまたはタップでの箱落下、積み上げ判定、ゲームオーバー、リトライ、ベストスコア保存まで実装しています。
