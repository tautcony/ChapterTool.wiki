# ChapterTool Wiki

ChapterTool 是一款基于 Avalonia 的跨平台章节编辑器，可从文本、光盘播放列表和媒体容器导入章节，完成编辑、校时、合并与格式转换后再导出。当前维护版本基于 .NET 10。

本文档说明 ChapterTool 的功能、操作流程与运行要求。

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
- [命令行](命令行)：`formats`、`inspect`、`convert` 和 GUI 启动
- [常见问题](常见问题)：外部工具、保存目录、帧率和日志排查

## 下载与源码

- [GitHub Releases](https://github.com/tautcony/ChapterTool/releases)
- [项目源码与 README](https://github.com/tautcony/ChapterTool)
- [浏览器 WASM 演示](https://tautcony.github.io/ChapterTool/)（Core 子集，便于快速体验导入/编辑/导出）
- 许可证：[GPLv3+](https://github.com/tautcony/ChapterTool#license)

框架依赖版需要 .NET 10 Runtime；从源码构建需要 .NET 10 SDK。`ffprobe`、`mkvextract` 和 `eac3to` 只在载入相应来源时需要，详见[支持的导入与导出格式](支持的导入与导出格式)。

设置文件默认位于用户本地配置目录下的 `ChapterTool/settings.json`（Windows 为 `%LOCALAPPDATA%`，macOS/Linux 为 `~/.local/share`），详见[设置](设置)。
