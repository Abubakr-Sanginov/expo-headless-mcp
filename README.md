# expo-headless-mcp

[![npm](https://img.shields.io/npm/v/expo-headless-mcp)](https://www.npmjs.com/package/expo-headless-mcp)
[![license: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![node >= 20](https://img.shields.io/badge/node-%3E%3D20-brightgreen)

**Let your AI assistant see and use your Expo / React Native app, without an emulator, a phone or a browser.**

An [MCP](https://modelcontextprotocol.io) server that renders your app to real PNG screenshots, taps, types, scrolls and hunts for bugs.

[Русская версия](README.ru.md)

<img src="docs/demo.png" alt="Screenshot rendered by expo-headless-mcp from a test app with a deliberate layout bug: a label overlapping the title" width="300">

*A frame rendered by the server from a test app. The overlapping label is a deliberate bug that the layout checks are there to catch.*

## Quick start

Claude Code:

```bash
claude mcp add expo -e EXPO_PROJECT=/path/to/your/app -- npx -y expo-headless-mcp
```

On native Windows:

```bash
claude mcp add expo -e EXPO_PROJECT=C:\path\to\your\app -- cmd /c npx -y expo-headless-mcp
```

Claude Desktop, Cursor and other clients:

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

Then ask:

> Open my app and check that the login form works.

## What you get

| Tool | What it does |
|---|---|
| `refresh_screen` | Rebuild the app and return a screenshot |
| `click_screen` | Tap by coordinates, `testID` or visible text; answer alerts |
| `type_text` | Type into a text field |
| `scroll_screen` | Scroll a list or scroll view |
| `describe_screen` | List elements, with warnings for overlap, clipped text and off-screen content |
| `auto_test` | Fill every input with varied data, press every button, report crashes, console errors, layout problems and dead buttons |
| `device_list`, `use_target`, `press_key` | Drive Expo Go on an Android device, emulator or iOS Simulator |

Full parameters: [tools reference](docs/tools.md).

## When to use it

- Your machine struggles to run an emulator.
- You want the assistant to check its own UI changes before saying "done".
- You want a quick smoke test of forms in several scripts (Latin, Cyrillic, CJK, Arabic, Hebrew, emoji).

## How it works

1. `esbuild` bundles your project and swaps `react-native` for a light shim; native-only packages become stubs.
2. The app runs in Node and renders through `react-reconciler`.
3. Yoga computes the layout and Skia (`@napi-rs/canvas`) paints the PNG.

More: [how it works](docs/how-it-works.md).

## Limitations

Headless mode is an **approximation**, not real iOS or Android:

- fonts, shadows, animations and native modules differ;
- `expo-router` and `react-navigation` are not supported;
- state resets on every `refresh_screen`;
- right-to-left layout (`I18nManager`) is not simulated.

Check important screens on a real device before release.

## Real device mode (optional)

The server can also drive Expo Go on an Android emulator or USB phone (through `adb`) or in a booted iOS Simulator (macOS with Xcode and idb). It asks for consent before controlling a physical phone or installing Expo Go, and only acts while Expo Go is in the foreground.

The Android path has been used on a real phone. The iOS path is tested against fake tools only and has not been run on a real Mac yet.

Details and safety model: [device mode](docs/device-mode.md).

## Documentation

- [Getting started](docs/getting-started.md)
- [Tools reference](docs/tools.md)
- [Device mode](docs/device-mode.md)
- [How it works](docs/how-it-works.md)
- [Troubleshooting](docs/troubleshooting.md)

## Contributing

Bug reports and pull requests are welcome: [open an issue](https://github.com/Abubakr-Sanginov/expo-headless-mcp/issues). A small app that reproduces a rendering problem is especially helpful.

```bash
git clone https://github.com/Abubakr-Sanginov/expo-headless-mcp
cd expo-headless-mcp
npm install
npm test
```

## License

[MIT](LICENSE)
