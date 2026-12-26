---
name: writing-tauri-desktop
description: 在开发 Tauri v2 桌面应用时使用：新增窗口、设计或者修改 UI 样式和字体，显示版本号，编译打包时使用。
---

# 开发 Tauri 桌面应用

适用于 Tauri v2 + Vue 3 + TypeScript 技术栈的桌面应用。

## 项目构建

- 开发：`npm run tauri dev`（改 Rust 后要重跑）
- 免安装 exe：`npm run tauri build -- --no-bundle`
- 字体和前端资源必须打进产物，禁止运行时下载

## 版本号

使用 `src-tauri/tauri.conf.json` 文件中的 "version" 字段设置版本号。

支持符合 SemVer 规范的语义化版本号，一个标准的 SemVer 版本号格式为：主版本号.次版本号.修订号（MAJOR.MINOR.PATCH），例如：1.4.2。

- 主版本号 (MAJOR)：当软件加入了不兼容的 API 修改时（也就是发生了“破坏性变更”，老代码直接升级可能会报错）。例子： 从 1.4.2 升级到 2.0.0。
- 次版本号 (MINOR)：当软件增加了向下兼容的新功能时（新增了功能，但原本的功能还能正常用）。例子： 从 1.4.2 升级到 1.5.0。
- 修订号 (PATCH)：当软件进行了向下兼容的错误修复 (Bug Fix) 时（没有新功能，只是修了 Bug）。例子： 从 1.4.2 升级 to 1.4.3。

如果要在 UI 上显示版本号，版本号后面要加上 git 的 commit id，便于追踪源码版本。假设版本号是 1.4.3，`git rev-parse --short HEAD` 的返回值是 943bd51 ，那么，UI 上显示的版本号应该是 `1.4.3-g943bd51` 。在编译打包的时候注入。

## UI样式

- **UI使用 PrimeVue 组件。** 唯一 UI 库是 PrimeVue 4 + Vue 3。非必要不要再引入UI组件。
- 默认使用 PrimeVue 4 的 Aura 主题，Primary 选择 noir，Surface 选择 slate 。
- 简体中文用 Noto Sans Simplified Chinese 字体，英文数字等用 Noto Sans Mono ，其他文字优先用 Noto Sans 。
- 必须使用的叠字顺序（先匹配先生效）：**Noto Sans Mono → Noto Sans Simplified Chinese → Noto Sans**
- 字体必须固定到本地。禁止用 Google Fonts、CDN、`@import url(...)` 或任何运行时下载来加载这些字体。
- 让用户参考 `references/ColorScheme.html` 选择UI配色，或者自定义。

