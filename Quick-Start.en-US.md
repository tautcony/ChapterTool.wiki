# Quick Start

## 1. Install and launch

Download the release package for your platform from [GitHub Releases](https://github.com/tautcony/ChapterTool/releases). Framework-dependent packages require the .NET 10 Runtime.

You can use ChapterTool as a desktop app, a .NET global tool, or in a browser through the [WASM demo](https://tautcony.github.io/ChapterTool/). External tools are only needed for the media types that use them; BDMV is handled by the built-in parser.

```bash
dotnet tool install --global ChapterTool
```

## 2. Load chapters

Click **Load** and choose a file or BDMV directory, or drag a source into the main window. The table shows chapter number, timestamp, title, and frames at the active frame rate. For sources with multiple Editions or segments, use the selector at the top of the window.

## 3. Edit

- Double-click a timestamp, title, or frame cell to edit it.
- Press `Insert` to add a row and `Delete` to remove selected rows.
- Select a frame rate in the upper-right corner. To convert timestamps rather than only their display, right-click it and choose **Convert to current frame rate**.
- Use the bottom controls for title templates, XML language, number offset, and Lua expressions.

## 4. Preview and save

Choose TXT, XML, QPFile, TimeCodes, TsmuxerMeta, CUE, JSON, WebVTT, or Celltimes. Press `F11` or click the eye icon to preview the final output, then press `Ctrl+S` to save. The default save directory is configured in Settings; otherwise the source directory is used.

For batch work, see [Command Line](Command-Line.en-US). For browser and package usage, see [Browser and Node.js](Browser-and-Node.js.en-US).

## Shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Load a source |
| `Ctrl+S` | Save |
| `Ctrl+R` / `F5` | Reload current source |
| `F11` | Preview final output |
| `Ctrl+L` | Open logs |
| `Insert` / `Delete` | Insert / delete chapters |
| `PageUp` / `PageDown` | Previous / next entry |
| `Ctrl+1`...`Ctrl+0` | Select entry 1...10 |
| `Alt+1`...`Alt+9`, `Alt+0` | Select output format |

Global shortcuts do not intercept typing in text or numeric inputs.
