# tirra



A Hugo theme for a digital garden. Your whole site is a folder of Markdown files:
notes, folders, and posts publish as pages. Nothing else to build.

*tirra* (ⵜⵉⵔⵔⴰ) means "writing" in Tamazight.

Demo: https://tirra-hugo.pages.dev/ · Requires Hugo ≥ 0.146.0

## Screenshots

<p align="center">
  <img src="https://raw.githubusercontent.com/himloul/tirra/main/images/sc.png" alt="Home, desktop" width="72%">
  <img src="https://raw.githubusercontent.com/himloul/tirra/main/images/sc-grid.png" alt="Articles, Grid" width="24%">
</p>

## What you get

- **Reading:** narrow column, TOC, reading time, scroll progress (CSS-only, so no bar in Firefox)
- **Writing:** plain Markdown with server-side KaTeX and `> [!type]` callouts
- **Navigation:** folders under `content/` become pages with breadcrumbs — an Obsidian vault drops in as-is
- **Web basics:** no JavaScript, dark mode follows the system, heading anchors, JSON-LD and Open Graph meta

## Install

```sh
git submodule add https://github.com/himloul/tirra.git themes/tirra
```

```toml
theme = "tirra"

[markup]
  _merge = "deep"
```

`_merge = "deep"` is required for the theme's markup defaults to apply.

## Start

Copy `exampleSite/` — edit `baseURL` and `title`, delete the demo posts. Palette, fonts, and width live under `[params.theme]` in `hugo.toml`; defaults are in `assets/css/main.css`. Set only the keys you want to override. Fonts are self-hosted in `static/fonts/`; `[params.theme.font]` only sets the CSS family names.

## License

MIT. See `LICENSE`.
