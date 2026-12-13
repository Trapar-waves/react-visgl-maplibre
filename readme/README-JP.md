<p align="center">
  <img src="../assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-visgl-maplibre

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-visgl-maplibre)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-visgl-maplibre)
![License](https://img.shields.io/github/license/Trapar-waves/react-visgl-maplibre)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-visgl-maplibre)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-visgl-maplibre/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[English](../README.md) | [中文](./README-CN.md) | [Русский язык](./README-RU.md)

> MapLibre 上に Deck.gl を重ねる地理空間 3D テンプレート。

![React VisGL MapLibre](../assets/readme/hero.svg)


## 🚀 ライブデモ

[trapar-waves.github.io/react-visgl-maplibre](https://trapar-waves.github.io/react-visgl-maplibre/)

![Features](../assets/readme/headers/features.svg)

- **統合地理空間スタック：** MapLibre GL JS によるベクトルマップ、Deck.gl による高性能 WebGL ベースの可視化レイヤー、Three.js によるカスタム 3D オブジェクトを React 環境内で統合。
- **React Three Fiber と react-three-map：** `@react-three/fiber` による宣言的 Three.js シーンと `react-three-map` による Three.js オブジェクトと MapLibre マップの移動・地形の同期。
- **Deck.gl レイヤーとエフェクト：** 集計用 HexagonLayer などの Deck.gl レイヤーやライティングなどのエフェクトに対応し、高度なデータ可視化を実現。
- **データローディング：** `@loaders.gl` を活用し、CSV や 3D Tiles など多様なデータフォーマットを効率的にロード・パース。
- **モダンな開発体験：**
  - Rsbuild による高速 HMR と最適化ビルド。
  - Tailwind CSS による迅速な UI 開発。
  - TypeScript による完全な型サポートでコード品質と開発体験を向上。
  - ESLint によるリントとフォーマット。
  - Husky による Git hooks でコード品質チェック。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **UI フレームワーク：** `React` (v19) — コンポーネントベース開発のコア。
- **マップエンジン：** `MapLibre GL JS` — オープンソースベクトルマップレンダリング。
- **可視化レイヤー：** `Deck.gl` — 高性能 WebGL2 データ可視化レイヤー。
- **3D レンダリング：** `Three.js` と `React Three Fiber` — 宣言的 3D シーングラフ。
- **マップ-3D ブリッジ：** `react-three-map` — Three.js オブジェクトとマップカメラの同期。
- **データローディング：** `@loaders.gl` — CSV、3D Tiles などのパース用モジュラーフレームワーク。
- **ビルドツール：** `Rsbuild` — Rspack ベースの高速ビルドツール。
- **スタイリング：** `Tailwind CSS` — ユーティリティファーストの CSS フレームワーク。
- **開発言語：** `TypeScript` — 静的型チェック。

依存関係の完全なリストは [package.json](../package.json) を参照してください。

![Getting Started](../assets/readme/headers/getting-started.svg)

## 前提条件

- Node.js（>= 18.x 推奨）
- パッケージマネージャー（npm、yarn、または pnpm）

### インストール

```bash
pnpm create trapar-waves
```

その他のパッケージマネージャー：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

次に `react-visgl-maplibre` テンプレートを選択し、`pnpm install` で依存関係をインストールして `pnpm dev` で起動します。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # 静的アセット
├── src/                # ソースコード
│   ├── App.tsx         # メインアプリケーションコンポーネント
│   ├── index.tsx       # React アプリのエントリーポイント
│   ├── deckgl/         # Deck.gl レイヤーとオーバーレイ設定
│   ├── source/         # MapLibre マップソースコンポーネント
│   └── global.css      # グローバルスタイル（Tailwind インポート）
├── rsbuild.config.ts   # Rsbuild 設定
├── tsconfig.json       # TypeScript 設定
├── eslint.config.js    # ESLint 設定
└── package.json        # プロジェクトの依存関係とスクリプト
```

## 🧹 チェックリスト

- [ ] `package.json` の `name` と `description` を変更する
- [ ] ページタイトルと favicon を差し替える
- [ ] `LICENSE` の著作権者を変更する
- [ ] `release.yml`（npm へ公開されます）と不要な `pages.yml` を削除する
- [ ] サブパス配下にデプロイする場合は `BASE_PATH` を設定する
- [ ] サンプルデータを削除する

## 🧭 どれを選ぶか

| テンプレート | こんなときに |
|---|---|
| React Tailwind | 最小構成の React + Tailwind ベースが欲しい |
| React Mantine Tailwind | 既製の Mantine コンポーネントと Tailwind ユーティリティを併用したい |
| React TanStack | 型安全なルーティングとサーバー状態キャッシュが欲しい |
| React Ant Design Pro | エンタープライズ向け管理画面の骨組みが欲しい |
| React Three MapLibre | MapLibre 上で 3D マップを描きたい |
| React VisGL MapLibre | Deck.gl で大規模な地理空間可視化をしたい |
| Vue Tailwind | 最小構成の Vue 3 ベースが欲しい |
| CLI Template | バンドルと色付きログを備えた Node CLI が欲しい |
| LLM Template | テスト付きの型安全な AI アプリが欲しい |

![Contributing](../assets/readme/headers/contributing.svg)

コントリビュートを歓迎します！以下の手順に従ってコントリビュートしてください：

1. リポジトリをフォーク
2. 機能ブランチを作成（`git checkout -b feature/amazing-feature`）
3. 変更をコミット（`git commit -m 'Add some amazing feature'`）
4. ブランチにプッシュ（`git push origin feature/amazing-feature`）
5. Pull Request を作成

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub プロフィール：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 リンク

- **リポジトリ：** https://github.com/Trapar-waves/react-visgl-maplibre
- **Issues：** https://github.com/Trapar-waves/react-visgl-maplibre/issues
- **ウェブサイト：** https://trapar-waves.github.io/website/
- **ドキュメント：** https://trapar-waves.github.io/website/docs/

---

名前は『エウレカセブン』のトラパー・ウェイヴに由来しています。
