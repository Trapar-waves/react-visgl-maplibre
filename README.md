<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-visgl-maplibre

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-visgl-maplibre)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-visgl-maplibre)
![License](https://img.shields.io/github/license/Trapar-waves/react-visgl-maplibre)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-visgl-maplibre)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-visgl-maplibre/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> Geospatial 3D template with Deck.gl overlays on MapLibre.

![React VisGL MapLibre](assets/readme/hero.svg)


## 🚀 Live demo

[trapar-waves.github.io/react-visgl-maplibre](https://trapar-waves.github.io/react-visgl-maplibre/)

![Features](assets/readme/headers/features.svg)

- **Integrated Geospatial Stack:** Combines MapLibre GL JS for vector maps, Deck.gl for high-performance WebGL-based visualization layers, and Three.js for custom 3D objects, all within a React environment.
- **React Three Fiber & react-three-map:** Uses `@react-three/fiber` for declarative Three.js scenes and `react-three-map` to synchronize Three.js objects with MapLibre map movements and terrain.
- **Deck.gl Layers & Effects:** Supports a wide range of Deck.gl layers (e.g., HexagonLayer for aggregations) and effects (e.g., lighting) for advanced data visualization.
- **Data Loading:** Incorporates `@loaders.gl` for efficient loading and parsing of various data formats like CSV and 3D Tiles.
- **Modern Development Experience:**
  - Built with Rsbuild for fast HMR and optimized builds.
  - Styled with Tailwind CSS for rapid UI development.
  - Fully typed with TypeScript for improved code quality and developer experience.
  - Linting and formatting with ESLint.
  - Git hooks with Husky for code quality checks.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **UI Framework:** `React` (v19) — Core for component-based development.
- **Map Engine:** `MapLibre GL JS` — Open-source vector map rendering.
- **Visualization:** `Deck.gl` — High-performance WebGL2 data visualization layers.
- **3D Rendering:** `Three.js` & `React Three Fiber` — Declarative 3D scene graph.
- **Map-3D Bridge:** `react-three-map` — Synchronizes Three.js objects with map camera.
- **Data Loading:** `@loaders.gl` — Modular framework for parsing CSV, 3D Tiles, and more.
- **Build Tool:** `Rsbuild` — Fast build tool based on Rspack.
- **Styling:** `Tailwind CSS` — Utility-first CSS framework.
- **Language:** `TypeScript` — Static type checking.

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Then pick the `react-visgl-maplibre` template, install dependencies with `pnpm install`, and start with `pnpm dev`.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── public/             # Static assets
├── src/                # Source code
│   ├── App.tsx         # Main application component
│   ├── index.tsx       # Entry point for React app
│   ├── deckgl/         # Deck.gl layer and overlay configuration
│   ├── source/         # MapLibre map source components
│   └── global.css      # Global styles (Tailwind imports)
├── rsbuild.config.ts   # Rsbuild configuration
├── tsconfig.json       # TypeScript configuration
├── eslint.config.js    # ESLint configuration
└── package.json        # Project dependencies and scripts
```

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/react-visgl-maplibre
- **Issues:** https://github.com/Trapar-waves/react-visgl-maplibre/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.
