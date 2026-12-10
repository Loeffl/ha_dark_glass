# Dark Glass

A dark, frosted-glass theme for Home Assistant, forked from [Frosted Glass](https://github.com/wessamlauf/homeassistant-frosted-glass-themes) by Wessam Lauf (MIT). Credit for the original design and most of the theme goes to him.

> ⚠️ **Note:** I built this project with AI assistance (Claude) for my own use and share it in case it's useful to someone. It is tailored to my setup and not widely tested. I provide little to no support and may not respond to issues or pull requests. Use at your own risk.

## What is this?

A dark-only variant of Frosted Glass, adjusted so that the sidebar, settings pages and dialogs match my dashboards. It is a work in progress.

## Requirements

- [HACS](https://hacs.xyz)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod) (the glass effect depends on it)

## Installation

1. In HACS, open the menu (three dots) → **Custom repositories**.
2. Add `https://github.com/Loeffl/ha_dark_glass` with category **Theme**.
3. Download **Dark Glass**, then restart Home Assistant (or reload themes).
4. Select **Dark Glass** in your profile.

Make sure your `configuration.yaml` loads themes:

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /local/community/lovelace-card-mod/card-mod.js
```

The `extra_module_url` entry makes card-mod load at startup. Without it, card-mod is only loaded after the first render, so the glass effect on the sidebar, header and badges can appear late or be missing on settings pages. If you use it, you can remove card-mod from your dashboard resources.

## License and credits

MIT. The original theme is © 2025 Wessam Lauf; see [LICENSE](LICENSE). Changes in this fork are © 2026 Loeffl.
