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

[English](../README.md) | [中文](./README-CN.md) | [日本語](./README-JP.md)

> Геопространственный 3D-шаблон с оверлеями Deck.gl поверх MapLibre.

![React VisGL MapLibre](../assets/readme/hero.svg)


## 🚀 Демо

[trapar-waves.github.io/react-visgl-maplibre](https://trapar-waves.github.io/react-visgl-maplibre/)

![Features](../assets/readme/headers/features.svg)

- **Интегрированный геопространственный стек:** Объединяет MapLibre GL JS для векторных карт, Deck.gl для высокопроизводительных слоев визуализации на основе WebGL и Three.js для пользовательских 3D-объектов в среде React.
- **React Three Fiber и react-three-map:** Использует `@react-three/fiber` для декларативных сцен Three.js и `react-three-map` для синхронизации 3D-объектов с перемещением и рельефом карты MapLibre.
- **Слои и эффекты Deck.gl:** Поддерживает широкий спектр слоев Deck.gl (например, HexagonLayer для агрегации) и эффектов (например, освещение) для продвинутой визуализации данных.
- **Загрузка данных:** Использует `@loaders.gl` для эффективной загрузки и парсинга различных форматов данных, таких как CSV и 3D Tiles.
- **Современный опыт разработки:**
  - Сборка на Rsbuild для быстрого HMR и оптимизированных билдов.
  - Стилизация с Tailwind CSS для быстрой разработки UI.
  - Полная поддержка TypeScript для повышения качества кода и удобства разработки.
  - Линтинг и форматирование с ESLint.
  - Git hooks с Husky для проверки качества кода.

![Tech Stack](../assets/readme/headers/tech-stack.svg)

- **UI фреймворк:** `React` (v19) — ядро для компонентной разработки.
- **Движок карт:** `MapLibre GL JS` — рендеринг векторных карт с открытым исходным кодом.
- **Слой визуализации:** `Deck.gl` — высокопроизводительные слои визуализации данных на WebGL2.
- **3D рендеринг:** `Three.js` и `React Three Fiber` — декларативный 3D-граф сцены.
- **Мост карта-3D:** `react-three-map` — синхронизация 3D-объектов с камерой карты.
- **Загрузка данных:** `@loaders.gl` — модульный фреймворк для парсинга CSV, 3D Tiles и др.
- **Инструмент сборки:** `Rsbuild` — быстрый инструмент сборки на основе Rspack.
- **Стилизация:** `Tailwind CSS` — утилитарный CSS-фреймворк.
- **Язык разработки:** `TypeScript` — статическая проверка типов.

Полный список зависимостей смотрите в [package.json](../package.json).

![Getting Started](../assets/readme/headers/getting-started.svg)

## Предварительные требования

- Node.js (рекомендуется >= 18.x)
- Менеджер пакетов (npm, yarn или pnpm)

### Установка

```bash
pnpm create trapar-waves
```

Другие менеджеры пакетов:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Затем выберите шаблон `react-visgl-maplibre`, установите зависимости через `pnpm install` и запустите `pnpm dev`.

![Project Structure](../assets/readme/headers/project-structure.svg)

```
├── public/             # Статические ресурсы
├── src/                # Исходный код
│   ├── App.tsx         # Основной компонент приложения
│   ├── index.tsx       # Точка входа React-приложения
│   ├── deckgl/         # Конфигурация слоев и оверлеев Deck.gl
│   ├── source/         # Компоненты источников карты MapLibre
│   └── global.css      # Глобальные стили (импорты Tailwind)
├── rsbuild.config.ts   # Конфигурация Rsbuild
├── tsconfig.json       # Конфигурация TypeScript
├── eslint.config.js    # Конфигурация ESLint
└── package.json        # Зависимости и скрипты проекта
```

## 🧹 Чек-лист

- [ ] Измените `name` и `description` в `package.json`
- [ ] Замените заголовок страницы и favicon
- [ ] Укажите своего правообладателя в `LICENSE`
- [ ] Удалите `release.yml` (он публикует пакет в npm) и ненужный `pages.yml`
- [ ] Задайте `BASE_PATH`, если сайт разворачивается по подпути
- [ ] Удалите демонстрационные данные

## 🧭 Какой шаблон выбрать

| Шаблон | Когда выбирать |
|---|---|
| React Tailwind | нужен минимальный каркас React + Tailwind |
| React Mantine Tailwind | нужны готовые компоненты Mantine вместе с утилитами Tailwind |
| React TanStack | нужны типобезопасный роутинг и кэш серверного состояния |
| React Ant Design Pro | нужен корпоративный каркас админки или дашборда |
| React Three MapLibre | нужны 3D-карты на MapLibre |
| React VisGL MapLibre | нужна масштабная геовизуализация на Deck.gl |
| Vue Tailwind | нужен минимальный каркас Vue 3 |
| CLI Template | нужен CLI на Node с бандлингом и цветными логами |
| LLM Template | нужно типизированное AI-приложение с тестами |

![Contributing](../assets/readme/headers/contributing.svg)

Участие приветствуется и высоко ценится! Пожалуйста, следуйте этим шагам для вклада:

1. Fork репозиторий
2. Создайте ветку для новой функции (`git checkout -b feature/amazing-feature`)
3. Зафиксируйте изменения (`git commit -m 'Add some amazing feature'`)
4. Отправьте изменения в ветку (`git push origin feature/amazing-feature`)
5. Откройте Pull Request

![License](../assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Автор

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **Профиль GitHub:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Ссылки

- **Репозиторий:** https://github.com/Trapar-waves/react-visgl-maplibre
- **Issues:** https://github.com/Trapar-waves/react-visgl-maplibre/issues
- **Сайт:** https://trapar-waves.github.io/website/
- **Документация:** https://trapar-waves.github.io/website/docs/

---

Название вдохновлено волнами трапар из «Эврики 7» — мы просто делаем шаблоны, которые на них катаются.
