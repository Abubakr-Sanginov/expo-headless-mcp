# expo-headless-mcp

[![npm](https://img.shields.io/npm/v/expo-headless-mcp)](https://www.npmjs.com/package/expo-headless-mcp)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![node >= 20](https://img.shields.io/badge/node-%3E%3D20-brightgreen)

**ИИ-ассистент видит ваше Expo / React Native приложение и управляет им без эмулятора, телефона и браузера.**

[MCP](https://modelcontextprotocol.io)-сервер: отрисовывает приложение в PNG-скриншоты, нажимает, печатает, прокручивает и ищет баги.

[English version](README.md)

<img src="docs/demo.png" alt="Screenshot rendered by expo-headless-mcp from a test app with a deliberate layout bug: a label overlapping the title" width="300">

*Кадр, отрисованный сервером из тестового приложения. Наложение текста сделано специально: такие ошибки находит проверка вёрстки.*

## Быстрый старт

Claude Code:

```bash
claude mcp add expo -e EXPO_PROJECT=/path/to/your/app -- npx -y expo-headless-mcp
```

Windows (без WSL):

```bash
claude mcp add expo -e EXPO_PROJECT=C:\path\to\your\app -- cmd /c npx -y expo-headless-mcp
```

Claude Desktop, Cursor и другие клиенты:

```json
{
  "mcpServers": {
    "expo": {
      "command": "npx",
      "args": ["-y", "expo-headless-mcp"],
      "env": { "EXPO_PROJECT": "/path/to/your/app" }
    }
  }
}
```

Потом попросите:

> Открой моё приложение и проверь, что форма входа работает.

## Инструменты

| Инструмент | Что делает |
|---|---|
| `refresh_screen` | Пересобирает приложение и возвращает скриншот |
| `click_screen` | Нажимает по координатам, `testID` или тексту; отвечает на алерты |
| `type_text` | Вводит текст в поле |
| `scroll_screen` | Прокручивает список |
| `describe_screen` | Список элементов с предупреждениями о наложении, обрезанном тексте и выходе за экран |
| `auto_test` | Заполняет все поля разными данными, нажимает все кнопки, сообщает о падениях, ошибках консоли, проблемах вёрстки и неработающих кнопках |
| `device_list`, `use_target`, `press_key` | Управляют Expo Go на Android-телефоне, эмуляторе или в iOS Simulator |

Все параметры: [справочник инструментов](docs/tools.md).

## Когда пригодится

- Компьютер с трудом тянет эмулятор.
- Нужно, чтобы ассистент сам проверял изменения интерфейса, прежде чем сказать «готово».
- Нужно быстро проверить формы на разных письменностях (латиница, кириллица, CJK, арабский, иврит, эмодзи).

## Как это работает

1. `esbuild` собирает проект и заменяет `react-native` лёгким шимом, нативные пакеты заменяются заглушками.
2. Приложение запускается в Node и рендерится через `react-reconciler`.
3. Yoga считает раскладку, Skia (`@napi-rs/canvas`) рисует PNG.

Подробнее: [как это устроено](docs/how-it-works.md).

## Ограничения

Headless-режим это **приближение**, а не настоящий iOS или Android:

- шрифты, тени, анимации и нативные модули отличаются;
- `expo-router` и `react-navigation` не поддерживаются;
- состояние сбрасывается при каждом `refresh_screen`;
- раскладка справа налево (`I18nManager`) не моделируется.

Перед релизом проверяйте важные экраны на настоящем устройстве.

## Режим реального устройства (по желанию)

Сервер может управлять Expo Go на Android-эмуляторе или телефоне по USB (через `adb`) и в запущенном iOS Simulator (macOS с Xcode и idb). Он спрашивает согласие перед управлением телефоном или установкой Expo Go и действует только, пока Expo Go на экране.

Android проверен на реальном телефоне. iOS тестировался только с имитацией инструментов, на настоящем Mac ещё не запускался.

Подробности и модель безопасности: [режим устройства](docs/device-mode.md).

## Документация (на английском)

- [Getting started](docs/getting-started.md)
- [Tools reference](docs/tools.md)
- [Device mode](docs/device-mode.md)
- [How it works](docs/how-it-works.md)
- [Troubleshooting](docs/troubleshooting.md)

## Участие в разработке

Сообщения об ошибках и pull request приветствуются: [создайте issue](https://github.com/Abubakr-Sanginov/expo-headless-mcp/issues). Особенно полезно маленькое приложение, на котором воспроизводится проблема отрисовки.

```bash
git clone https://github.com/Abubakr-Sanginov/expo-headless-mcp
cd expo-headless-mcp
npm install
npm test
```

## Лицензия

[MIT](LICENSE)
