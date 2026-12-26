# Wizard's Attic — Antigravity Theme Plugin

<p align="center">
  <img src="assets/logo.svg" alt="Wizard's Attic Logo" width="128" height="128" />
</p>

A dark UI theme plugin for the **Google Antigravity App** inspired by classic 1980s fantasy twilight art—pairing cool slate-indigo stone shadows and moonlit cobalt accents with a warm golden lantern aura and painterly Gothic garret wallpapers.

<p align="center">
  <img src="assets/preview-home.jpg" alt="Wizard's Attic theme Home view in Google Antigravity" width="100%" />
</p>

## What's Included

- **Dark UI Palette** — Deep obsidian/slate surfaces (`#0a0a0a`, `#121212`) with warm parchment foreground text (`#e8e6e1`), candlelit gold primary accents (`#d9b56c`), and moonlit cobalt inline code (`#9ebbd8`), including tuned Strong Contrast overrides.
- **Custom Syntax Highlighting** — Balanced Prism token colors for comments, keywords, functions, strings, types, and diffs.
- **Bundled SVG Wallpapers** — Custom painterly Gothic attic wallpapers for both the **Home** (`assets/home-attic.svg`) and **Chat** (`assets/chat-attic.svg`) views.

## Requirements

- **Google Antigravity App** `v2.42.0+` (local desktop app)

## Installation

### Option 1: Install via Antigravity CLI

```bash
agy plugin install https://github.com/tommulkins/wizards-attic
```

### Option 2: Manual Install

Clone or download this repository into your global Antigravity plugins directory:

```bash
git clone https://github.com/tommulkins/wizards-attic.git ~/.gemini/config/plugins/wizards-attic
```

## Applying the Theme

1. Open the **Antigravity App**.
2. Go to **Plugins > Installed**, select **Wizard's Attic**, and click **Apply** on the theme card under **Themes**.
3. Open **New chat** (Home) or any conversation to see the wallpapers in action.
4. You can switch themes or revert to `Default` anytime under **Settings > Appearance > Preset**.

## More Antigravity Plugins

- **[Session Analyzer](https://github.com/tommulkins/antigravity-plugin-session-analyzer)** — A read-only Antigravity MCP App plugin for per-session forensics and perpetual improvement: inspect tool failures, verification gaps, and cache resets, and turn findings into rules, lint gates, and tests.

## License

[MIT](LICENSE)
