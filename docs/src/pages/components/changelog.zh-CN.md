---
title: 组件更新日志
sourceFile: components/changelog.zh-CN.md
---

## V1.1.0 {#v1-1-0}

发布日期：2026-11-30

本版本新增 CategorySearch、Code、Comment、Cron、Heatmap、Highlight、InputTag 等多个 Pro 组件，并完善 Scrollbar 的渐隐配置、轨道跳转与 RTL 支持。

**✨ 新功能 Features**

* feat(heatmap)：新增 Heatmap 热力图组件（[#9](https://github.com/antdv-next/antdv-next-pro/pull/9)）
* feat(input-tag)：新增 InputTag 标签输入组件（[#11](https://github.com/antdv-next/antdv-next-pro/pull/11)）
* feat(scrollbar)：新增显式的渐隐方向与尺寸配置（`scrollFade` / `scrollFadeSize`）（[#16](https://github.com/antdv-next/antdv-next-pro/pull/16)）
* feat(cron)：新增 Cron 表达式组件（[#17](https://github.com/antdv-next/antdv-next-pro/pull/17)）
* feat(comment)：新增 Comment 评论组件（[#21](https://github.com/antdv-next/antdv-next-pro/pull/21)）
* feat(highlight)：新增 Highlight 文本高亮组件，支持字符串 / 正则关键词、`findChunks` 自定义区间、`#highlight` 插槽 / `highlightRender`、语义化 `classes` / `styles`、ProConfigProvider 全局配置，并导出不依赖 Vue 的 `getHighlightChunks`（[#25](https://github.com/antdv-next/antdv-next-pro/pull/25)）
* feat(category-search)：新增 CategorySearch 分类搜索组件，按维度组合筛选条件，支持单选 / 多选、日期区间、数字区间、文本和自定义值面板（[#27](https://github.com/antdv-next/antdv-next-pro/pull/27)）
* feat(code)：新增 Code 代码展示组件，支持行号、自动换行、复制、基于行前缀的 Diff 和明暗主题；语法高亮通过 `highlighter` 属性或 `ProConfigProvider` 注入（[#28](https://github.com/antdv-next/antdv-next-pro/pull/28)）
* feat(scrollbar)：支持点击轨道跳转
* feat(comment)：新增 `actions` 属性，`author` / `datetime` / `content` 支持 `VueNode`；**不兼容变更**：语义节点 `content` 改名为 `main`，`body` 改名为 `content`（[#30](https://github.com/antdv-next/antdv-next-pro/pull/30)）
* feat(heatmap)：新增 `timeZone`（`'UTC'` / `'local'`），默认色阶改为从 token 派生；**不兼容变更**：组件 Token `colorScale` 拆分为 `activeColor1`–`activeColor4`（[#31](https://github.com/antdv-next/antdv-next-pro/pull/31)）
* feat(cron)：新增 `defaultValue` 支持非受控用法，cronstrue 语言按需加载（[#32](https://github.com/antdv-next/antdv-next-pro/pull/32)）
* feat(input-tag)：新增 `prefix` / `suffix` / `clearIcon` 属性与 `maxTagPlaceholder`，透传 `keydown` / `keyup`；**不兼容变更**：`collapseTags` / `maxCollapseTags` 改为 `maxTagCount`，`collapseTagsTooltip` 改为 `maxTagTooltip`（[#33](https://github.com/antdv-next/antdv-next-pro/pull/33)）

**🐞 问题修复 Fixes**

* fix：对齐 InputTag / Heatmap / Cron 与组件约定（[#19](https://github.com/antdv-next/antdv-next-pro/pull/19)）
* fix(scrollbar)：修复 RTL 模式下水平滚动方向错误的问题（[#22](https://github.com/antdv-next/antdv-next-pro/pull/22)）
* fix(scrollbar)：修复滑块按轨道计算尺寸与轨道跳动问题
* fix(cron)：优化文本描述与控件交互，移除 input 事件并修复年份默认值

## V1.0.2 {#v1-0-2}

发布日期：2026-09-01

本版本新增 ProConfigProvider 全局配置能力，并提供与 antdv-next 保持一致的 locale wrapper。

**✨ 新功能 Features**

* feat(config-provider)：新增 ProConfigProvider，继承 Antdv ConfigProvider 配置，并提供可按公开 locale 路径导入的语言包包装器。

## V1.0.0 {#v1-0-0}

发布日期：2026-08-29

`@antdv-next/pro` 首个正式版本。本包从 antdv-next 主仓库独立出来，面向高频 Pro 场景沉淀开箱即用的增强组件，并配套独立的文档站点与工程基础设施。

**✨ 新功能 Features**

* feat(scrollbar)：新增 Scrollbar 滚动条容器组件，支持内容尺寸变化观测、auto / visible / hidden 三种可见性模式、有/无动画的显隐过渡，以及 `classes` / `styles` 语义化定制（[#2](https://github.com/antdv-next/antdv-next-pro/pull/2)）

## 如何维护本页 {#maintaining-this-page}

本页面为手工维护：每次发版时，从合并的 Pull Request 描述中的「📝 Change Log」区块整理条目，**只记录组件行为相关的新功能（feat）与问题修复（fix）两类，文档类变更不记录**，追加到文件头部。具体流程见 [RELEASE.md](https://github.com/antdv-next/antdv-next-pro/blob/main/RELEASE.md)。
