# 蓝托帕石 / Blue Topaz for Morz

Morz 的第一个市场主题：Blue Topaz 的 Morz 适配版，保留上游的视觉签名——托帕蓝、
蓝色标题阶梯（暗色下绿→青→蓝→紫）、着色引言、圆角代码/表格卡片——不含 Obsidian 专属 UI。

上游主题：[Blue Topaz](https://github.com/PKM-er/Blue-Topaz_Obsidian-css)，
由 whyt-byte 与 PKMer 社区维护，MIT 许可。本适配版同样 MIT，署名见 [LICENSE](LICENSE)。

## 安装

Morz → **设置 → 外观 → 主题市场** → 选择「蓝托帕石」→ 安装。
明暗两套变体随「深色模式」偏好自动切换，无需额外插件。

## 槽位模块（v1.1.0）

自 1.1.0 起按 Morz 主题模块规范 v1.5 拆分为 11 个槽位，可在「设置 → 外观 → 主题设置与混搭」
里逐槽替换成内置主题或其它模块主题，也可被其它底主题单独借用（例如只借用 Blue Topaz 的
侧栏彩色文件夹 / 文件图标或标题阶梯）：

```text
modules/
  colors.css (+colors-dark.css)       配色板、6 套 Topaz Community 配色、背景效果、波浪
  typography.css                      字体、字号、行高、段距、行宽
  headings.css (+headings-dark.css)   蓝色/暗色彩虹标题阶梯、H1/H2 角标与下划线
  code.css (+code-dark.css)           行内代码、代码块卡片、语法高亮
  lists.css (+lists-dark.css)         列表标记、任务复选框、圆形勾选框
  quote.css (+quote-dark.css)         引用、Callout、5 种引用框样式
  tables.css (+tables-dark.css)       表格卡片
  misc.css (+misc-dark.css)           链接、强调、高亮、kbd、分隔线、标签
  sidebar.css (+sidebar-dark.css)     文件树行、彩色文件夹、文件夹/文件图标、层级导线
  titlebar.css (+titlebar-dark.css)   标题栏
  statusbar.css (+statusbar-dark.css) 状态栏
```

主题设置按槽位分块声明：只借用某个槽位时，对应的设置项会跟着出现，参数值仍保存在
「蓝托帕石」名下。`theme.css` 只保留基础 `--ui-font` 与说明，`theme-dark.css` 留给兼容入口。

## 文件

| 文件 | 用途 |
|---|---|
| `theme.css` | 基础规则（`--ui-font` + 槽位说明） |
| `theme-dark.css` | 基础暗色兼容文件（暗色规则在 `modules/*-dark.css`） |
| `modules/*.css` | 11 个槽位模块（`-dark.css` 为暗色补丁） |
| `export.css` | 导出 HTML/PDF 时的精修规则（页码、书签排版） |

## 自定义

设置 → **外观 → 主题设置与混搭** 打开 Blue Topaz 设置（配色、背景、文件树、列表、标题、
提示块、引用框、标签等）；设置 → **自定义 CSS** 可直接覆盖；主题暴露稳定的 `--bt-*` 变量集。
深色写作面等细节说明见 Morz 帮助中心。
