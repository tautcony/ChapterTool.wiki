# 浏览器与 Node.js

ChapterTool 提供浏览器版和 Node.js 包。两者都使用可移植的章节处理功能，不需要打开桌面应用。

## 浏览器 WebAssembly

浏览器版可以直接导入章节、编辑时间和名称、应用表达式、预览输出并下载结果。

### 使用方式

- 在线使用：[打开 WASM 演示](https://tautcony.github.io/ChapterTool/)。

本地运行需要 .NET 10 SDK：

```bash
dotnet run --project src/ChapterTool.Wasm/ChapterTool.Wasm.csproj --launch-profile ChapterTool.Wasm
```

### 浏览器版支持范围

- 可以从字节内容导入文本、XML、WebVTT、CUE、MPLS、IFO、XPL，以及 FLAC/TAK 中的内嵌 CUE。
- 支持章节编辑、片段选择与合并、表达式、预览、导出、拖放和浏览器下载。
- 不调用 `ffprobe`、`mkvextract` 或 `eac3to`，也不能直接打开桌面应用使用的本地路径；BDMV 目录和媒体容器等依赖桌面路径或外部工具的来源不在浏览器支持范围内。
- 保存结果通过浏览器下载；不能选择桌面应用中的默认保存目录。

## Node.js 包

`@chaptertool/node` 将可移植的章节处理功能提供给 Node.js 程序，适合脚本、自动化任务和服务端程序。

### 安装

```bash
npm install @chaptertool/node
```

### 基本用法

```js
import { readFile } from "node:fs/promises";
import { ChapterTool } from "@chaptertool/node";

const tool = new ChapterTool();
const imported = await tool.import(await readFile("chapters.txt"), {
  fileName: "chapters.txt"
});

const chapterSet = imported.groups[0].entries[0].chapterSet;
const exported = await tool.export(chapterSet, { format: "xml" });

if (!exported.success) {
  throw new Error(exported.diagnostics.map((item) => item.message).join("\n"));
}

console.log(exported.content);
```

### 使用限制

- 使用者只需要安装 Node.js，不需要 .NET SDK。
- 运行时要求 Node.js 20、22、24 或更高版本。
- 支持 UTF-8 字符串、Buffer 和 Uint8Array 输入。
- 只能处理可移植的字节输入格式，不调用 `ffprobe`、`mkvextract` 或其他桌面外部工具。
- 单次导入最多 64 MiB；超过限制会抛出 `RangeError`，错误代码为 `INPUT_TOO_LARGE`。
- 不包含桌面工作区、浏览器下载、设置、日志和文件选择器。
