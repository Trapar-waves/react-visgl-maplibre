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

[English](../README.md) | [日本語](./README-JP.md) | [Русский язык](./README-RU.md)

> 在 MapLibre 上叠加 Deck.gl 的地理空间 3D 模板。

![React VisGL MapLibre](../assets/readme/hero.svg)


## 🚀 在线演示

[trapar-waves.github.io/react-visgl-maplibre](https://trapar-waves.github.io/react-visgl-maplibre/)

![Features](../assets/readme/headers/features.svg)

- **集成地理空间技术栈：** 结合 MapLibre GL JS 用于矢量地图、Deck.gl 用于高性能 WebGL 可视化图层、Three.js 用于自定义 3D 对象，全部运行在 React 环境中。
- **React Three Fiber 与 react-three-map：** 使用 `@react-three/fiber` 实现声明式 Three.js 场景，通过 `react-three-map` 将 Three.js 对象与 MapLibre 地图移动和地形同步。
- **Deck.gl 图层与效果：** 支持多种 Deck.gl 图层（如用于聚合的 HexagonLayer）和效果（如光照），实现高级数据可视化。
- **数据加载：** 集成 `@loaders.gl`，高效加载和解析 CSV、3D Tiles 等多种数据格式。
- **现代开发体验：**
  - 基于 Rsbuild 构建，支持快速 HMR 和优化打包。
  - 使用 Tailwind CSS 实现快速 UI 开发。
  - 完整的 TypeScript 类型支持，提升代码质量和开发体验。
  - 使用 ESLint 进行代码检查和格式化。
  - 通过 Husky 集成 Git hooks 进行代码质量检查。

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **UI 框架：** `React` (v19) — 组件化开发核心。
- **地图引擎：** `MapLibre GL JS` — 开源矢量地图渲染。
- **可视化层：** `Deck.gl` — 高性能 WebGL2 数据可视化图层。
- **3D 渲染：** `Three.js` 与 `React Three Fiber` — 声明式 3D 场景图。
- **地图-3D 桥接：** `react-three-map` — 将 Three.js 对象与地图相机同步。
- **数据加载：** `@loaders.gl` — 用于解析 CSV、3D Tiles 等格式的模块化框架。
- **构建工具：** `Rsbuild` — 基于 Rspack 的快速构建工具。
- **样式方案：** `Tailwind CSS` — 实用优先的 CSS 框架。
- **开发语言：** `TypeScript` — 静态类型检查。

查看 [package.json](../package.json) 获取完整的依赖列表。

![Getting Started](../assets/readme/headers/getting-started.svg)

### 前置条件

- Node.js >= 24
- pnpm、npm 或 bun

### 安装

```bash
pnpm create trapar-waves
```

其他包管理器：

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

接着选择 `react-visgl-maplibre` 模板，用 `pnpm install` 安装依赖，再用 `pnpm dev` 启动。

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # 静态资源
├── src/                # 源代码
│   ├── App.tsx         # 主应用组件
│   ├── index.tsx       # React 应用入口点
│   ├── deckgl/         # Deck.gl 图层和覆盖层配置
│   ├── source/         # MapLibre 地图源组件
│   └── global.css      # 全局样式（Tailwind 导入）
├── rsbuild.config.ts   # Rsbuild 配置
├── tsconfig.json       # TypeScript 配置
├── eslint.config.js    # ESLint 配置
└── package.json        # 项目依赖和脚本
```

## 🧹 使用清单

- [ ] 修改 `package.json` 的 `name` 与 `description`
- [ ] 替换页面标题与 favicon
- [ ] 修改 `LICENSE` 中的版权持有人
- [ ] 删除 `release.yml`（会发布到 npm）与不需要的 `pages.yml`
- [ ] 部署到子路径时设置 `BASE_PATH`
- [ ] 清掉示例数据

## 🧭 选哪个

| 模板 | 适用场景 |
|---|---|
| React Tailwind | 需要最小的 React + Tailwind 基座 |
| React Mantine Tailwind | 需要现成的 Mantine 组件与 Tailwind 工具类 |
| React TanStack | 需要类型安全路由与服务端状态缓存 |
| React Ant Design Pro | 需要企业级中后台骨架 |
| React Three MapLibre | 需要基于 MapLibre 的 3D 地图 |
| React VisGL MapLibre | 需要 Deck.gl 大规模地理可视化 |
| Vue Tailwind | 需要最小的 Vue 3 基座 |
| CLI Template | 需要带打包与彩色日志的 Node CLI |
| LLM Template | 需要带测试的类型化 AI 应用 |

![Contributing](../assets/readme/headers/contributing.svg)

欢迎贡献，非常感谢！请按照以下步骤贡献：

1. Fork 仓库
2. 创建特性分支（`git checkout -b feature/amazing-feature`）
3. 提交更改（`git commit -m 'Add some amazing feature'`）
4. 推送到分支（`git push origin feature/amazing-feature`）
5. 创建 Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 作者

- **Rikka：** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub 主页：** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 链接

- **仓库：** https://github.com/Trapar-waves/react-visgl-maplibre
- **Issues：** https://github.com/Trapar-waves/react-visgl-maplibre/issues
- **网站：** https://trapar-waves.github.io/website/
- **文档：** https://trapar-waves.github.io/website/docs/

---

名字取自《交响诗篇》中的 trapar 波——我们只是造一些能乘上它们的模板。
