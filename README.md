# DevArt Widgets

Professional Joomla 6 widgets package for editorial, magazine, portal, business, events, video, and high-performance content websites.

![Joomla](https://img.shields.io/badge/Joomla-6.x-blue)
![PHP](https://img.shields.io/badge/PHP-8.3%2B-green)
![Release](https://img.shields.io/badge/Version-2.0.6-orange)
![License](https://img.shields.io/badge/License-GPL--3.0--or--later-red)

---

## Overview

DevArt Widgets is a modern Joomla 6 native widget builder designed for editorial websites, magazines, portals, newspapers, corporate websites, business directories, event websites, video portals, and high-traffic production environments.

Create professional frontend content blocks using multiple templates, multiple native content sources, Custom Lists, cache-first rendering, production-safe import/export tools, responsive typography controls, template-aware customization, and modern Joomla 6 architecture.

Version **2.0.6** enables the content plugin on fresh install (shortcodes + article cache bumps), skips component postflight on uninstall when data is dropped, and fixes the stale `WidgetPathsTest`. Host-local Custom Items / Custom Lists stay in-product. Sources companion remains **1.0.3**.

Built specifically for Joomla 6 and PHP 8.3+ with strict typing, modern MVC architecture, and enterprise-oriented performance principles.

---

## What’s new in 2.0.6

- Fresh install enables `plg_content_devartwidgets` (updates preserve intentional disable)
- Component installer skips postflight on uninstall (`keep_data_on_uninstall=0` no longer recreates empty list tables)
- Fix `WidgetPathsTest` for the post-2.0.3 `JPATH_CACHE` shared cache base
- Replace remaining `getQuery(true)` with `createQuery()` in the package installer and content plugin

## What’s new in 2.0.5 / 2.0.4

- 2.0.5: GPL-3.0-or-later, GitHub URLs → `devart-widgets`, Dashboard hub cards, Sources **1.0.3**
- 2.0.4: Hover Feature Cards mobile flicker fix (desktop hover gated; mobile tap-to-toggle overlay)

---

## Requirements

- Joomla 6.0+
- PHP 8.3+

## Package

- Package: `pkg_devartwidgets`
- Version: `2.0.6`
- SHA-256: `5ee1a0cb2714d648ca5c702afaacfc72bbb2f38d9e4bd518c1d2c153030c2d92`
- Extensions: `com_devartwidgets`, `mod_devartwidget`, `plg_content_devartwidgets`
- Bundled companion: `pkg_devartsources` 1.0.3
- Languages: 15 locales (`en-GB`, `el-GR`, `fr-FR`, `de-DE`, `es-ES`, `it-IT`, `pt-PT`, `cs-CZ`, `nl-NL`, `pl-PL`, `ru-RU`, `uk-UA`, `ja-JP`, `tr-TR`, `zh-CN`)

## Install / Update

1. Install or update `pkg_devartwidgets_v2.0.6.zip` via Joomla Installer (or Joomla Update when advertised).
2. Sources is installed/upgraded automatically from the bundled companion when needed.
3. Confirm Components → DevArt Widgets → Options → **Source engine** is `Plugin` (or keep your explicit choice).

## Links

- Releases: https://github.com/devartgr/devart-widgets/releases
- Update stream: https://raw.githubusercontent.com/devartgr/devart-widgets/main/update.xml
- Changelog: https://raw.githubusercontent.com/devartgr/devart-widgets/main/changelog.xml
- Site: https://devart.gr

## License

GNU General Public License version 3 or later.

> DevArt is not affiliated with or endorsed by the Joomla! Project or Open Source Matters, Inc.
> Joomla! is a registered trademark of Open Source Matters, Inc.
