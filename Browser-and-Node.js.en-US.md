# Browser and Node.js

ChapterTool provides a browser edition and a Node.js package built on its portable chapter-processing functionality.

## Browser WebAssembly

Use the [WASM demo](https://tautcony.github.io/ChapterTool/) to import, edit, transform, preview, and download chapters. To run locally, use the .NET 10 SDK:

```bash
dotnet run --project src/ChapterTool.Wasm/ChapterTool.Wasm.csproj --launch-profile ChapterTool.Wasm
```

The browser app imports text, XML, WebVTT, CUE, MPLS, IFO, XPL, and embedded CUE in FLAC/TAK bytes. It supports editing, segment selection and merging, expressions, export, drag and drop, and downloads. It cannot call `ffprobe`, `mkvextract`, or `eac3to`, cannot use desktop local paths, and does not support BDMV directories or media-container sources that need desktop paths or external tools. Saves are browser downloads.

## Node.js package

Install `@chaptertool/node` for scripts, automation, and services:

```bash
npm install @chaptertool/node
```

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

Node.js 20, 22, 24, or later is required; no .NET SDK is needed by consumers. The package accepts UTF-8 strings, Buffer, and Uint8Array input, handles portable byte-input formats only, and has a 64 MiB import limit (`RangeError` code `INPUT_TOO_LARGE`). It does not provide the desktop workspace, settings, logs, file picker, or browser downloads.
