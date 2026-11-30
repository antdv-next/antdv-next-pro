---
title: Component Changelog
sourceFile: components/changelog.en-US.md
---

## V1.1.0 {#v1-1-0}

Release Date: 2026-11-30

This release adds CategorySearch, Code, Comment, Cron, Heatmap, Highlight, and InputTag components, and improves Scrollbar fade hints, track jump, and RTL support.

**✨ Features**

* feat(heatmap): introduce Heatmap component ([#9](https://github.com/antdv-next/antdv-next-pro/pull/9))
* feat(input-tag): introduce InputTag component ([#11](https://github.com/antdv-next/antdv-next-pro/pull/11))
* feat(scrollbar): add explicit direction and size props (`scrollFade` / `scrollFadeSize`) for edge fade hints ([#16](https://github.com/antdv-next/antdv-next-pro/pull/16))
* feat(cron): introduce Cron component ([#17](https://github.com/antdv-next/antdv-next-pro/pull/17))
* feat(comment): introduce Comment component ([#21](https://github.com/antdv-next/antdv-next-pro/pull/21))
* feat(highlight): add `Highlight` component for highlighting keywords in plain text, with string / RegExp keywords, `findChunks`, `#highlight` slot / `highlightRender`, semantic `classes` / `styles`, ProConfigProvider defaults, and the Vue-free `getHighlightChunks` helper ([#25](https://github.com/antdv-next/antdv-next-pro/pull/25))
* feat(category-search): add CategorySearch component for building filter conditions by dimension, supporting select (single / multiple), date range, number range, text and custom value panels ([#27](https://github.com/antdv-next/antdv-next-pro/pull/27))
* feat(code): add Code component for displaying code with line numbers, word wrap, copy, prefix-based diff and light/dark schemes; syntax highlighting is injected through the `highlighter` prop or `ProConfigProvider` ([#28](https://github.com/antdv-next/antdv-next-pro/pull/28))
* feat(scrollbar): support clicking the track to jump
* feat(comment): add `actions` prop, and accept `VueNode` for `author` / `datetime` / `content`; **breaking**: semantic node `content` is renamed to `main`, and `body` to `content` ([#30](https://github.com/antdv-next/antdv-next-pro/pull/30))
* feat(heatmap): add `timeZone` (`'UTC'` / `'local'`) and derive the default color scale from tokens; **breaking**: the `colorScale` component token is split into `activeColor1`–`activeColor4` ([#31](https://github.com/antdv-next/antdv-next-pro/pull/31))
* feat(cron): add `defaultValue` for uncontrolled usage and load cronstrue locales on demand ([#32](https://github.com/antdv-next/antdv-next-pro/pull/32))
* feat(input-tag): add `prefix` / `suffix` / `clearIcon` props and `maxTagPlaceholder`, and forward `keydown` / `keyup`; **breaking**: `collapseTags` / `maxCollapseTags` are replaced by `maxTagCount`, and `collapseTagsTooltip` by `maxTagTooltip` ([#33](https://github.com/antdv-next/antdv-next-pro/pull/33))

**🐞 Fixes**

* fix: align InputTag / Heatmap / Cron with component conventions ([#19](https://github.com/antdv-next/antdv-next-pro/pull/19))
* fix(scrollbar): fix horizontal scrolling direction in RTL mode ([#22](https://github.com/antdv-next/antdv-next-pro/pull/22))
* fix(scrollbar): size the thumb against the track and fix the track jump
* fix(cron): optimize the textual description and controls, remove the input event and fix year defaults

## V1.0.2 {#v1-0-2}

Release Date: 2026-09-01

This release adds ProConfigProvider and locale wrappers that mirror antdv-next locale objects.

**✨ Features**

* feat(config-provider): add ProConfigProvider with the Antdv ConfigProvider surface and locale wrappers available through public locale import paths.

## V1.0.0 {#v1-0-0}

Release Date: 2026-08-29

The first official release of `@antdv-next/pro`. This package is split out of the antdv-next monorepo to provide ready-to-use components for high-frequency Pro scenarios, shipped with a dedicated docs site and engineering infrastructure.

**✨ Features**

* feat(scrollbar): add the Scrollbar container component with content-size observation, `auto` / `visible` / `hidden` visibility modes, animated and static transitions, and `classes` / `styles` semantic customization ([#2](https://github.com/antdv-next/antdv-next-pro/pull/2))

## Maintaining This Page {#maintaining-this-page}

This page is maintained by hand: on every release, collect the entries from the "📝 Change Log" section of the merged Pull Requests, **recording only component-behavior features (`feat`) and bug fixes (`fix`) — docs-only changes are excluded** — and prepend a new version block. See [RELEASE.md](https://github.com/antdv-next/antdv-next-pro/blob/main/RELEASE.md) for the full process.
