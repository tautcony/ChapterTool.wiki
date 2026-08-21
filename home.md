# ChapterTool Wiki

ChapterTool 是一款跨平台章节编辑器，支持从文本、光盘播放列表、媒体容器与多种章节格式导入内容，完成编辑、时间变换、合并与格式转换后再导出。

本文档介绍桌面应用、命令行工具、浏览器版和 Node.js 包的使用方式。

## 从这里开始

- [快速开始](快速开始)：安装、载入、编辑、预览和保存
- [支持的导入与导出格式](支持的导入与导出格式)：格式、扩展名和外部工具要求
- [章节载入与保存](章节载入与保存)：完整的载入、重新载入、保存流程
- [编辑章节条目](编辑章节条目)：改单元格、插入、删除和生成 Zones
- [编辑时间戳](编辑时间戳)：单项修改、帧平移和 Lua 批量表达式
- [编辑章节名](编辑章节名)：保留原名、统一模板和模板文件
- [帧率切换与帧数的计算](帧率切换与帧数的计算)：自动检测、显示与实际帧率转换
- [章节片段的切换与合并](章节片段的切换与合并)：多 Edition、MPLS/IFO 片段和追加合并
- [设置](设置)：语言、外部工具、输出编码、主题与字体
- [命令行](命令行)：`formats`、`inspect`、`convert`、Lua 表达式与帧率覆盖
- [浏览器与 Node.js](浏览器与Node.js)：WASM 在线体验与 Node.js 包使用
- [常见问题](常见问题)：外部工具、保存目录、帧率和日志排查

## 使用方式

- **桌面应用**：适合交互式编辑、预览和保存章节。
- **命令行工具**：适合检查来源、批量转换和脚本处理，详见[命令行](命令行)。
- **浏览器版**：无需安装桌面应用即可在浏览器中导入、编辑和导出章节，详见[浏览器与 Node.js](浏览器与Node.js)。
- **Node.js 包**：适合在 JavaScript 或 TypeScript 程序中调用章节处理功能，详见[浏览器与 Node.js](浏览器与Node.js)。

## 下载与源码

- [GitHub Releases](https://github.com/tautcony/ChapterTool/releases)
- [项目源码与 README](https://github.com/tautcony/ChapterTool)
- [浏览器 WASM 演示](https://tautcony.github.io/ChapterTool/)
- 许可证：[GPLv3+](https://github.com/tautcony/ChapterTool#license)

框架依赖版需要 .NET 10 Runtime；从源码构建需要 .NET 10 SDK。`ffprobe` 和 `mkvextract` 只在载入相应媒体来源时需要，BDMV 目录使用内置托管解析器，详见[支持的导入与导出格式](支持的导入与导出格式)。

设置文件默认位于用户本地配置目录下的 `ChapterTool/settings.json`（Windows 使用 `%LOCALAPPDATA%`，macOS 使用 `~/Library/Application Support`，Linux 使用 `~/.local/share`），详见[设置](设置)。
