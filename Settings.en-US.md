# Settings

Open Settings with the gear icon in the upper-right corner. Changes apply immediately in the session; click **Save** to persist them. The folder button opens the settings directory and **Restore defaults** restores application, theme, font, and output defaults.

## General

- **UI language**: Simplified Chinese, English, or Japanese. The window and log display refresh after a change.
- **Default save directory**: used by `Ctrl+S` / Save; leave blank to use the loaded-source directory. The desktop UI has no temporary Save As path.

## External tools

- **MKVToolNix / mkvextract** is preferred for `.mkv`, `.mka`, `.mks`, and `.webm`.
- BDMV directories use the built-in managed parser and need no external tool.
- **ffprobe** reads general media and is a limited Matroska fallback.

Paths can name an executable or be left blank for discovery through `PATH` and standard locations. **Check tools** shows discovery results and resolved paths.

## Output defaults

- Set the default save format and XML language (`und` by default).
- Choose GUI output encoding: UTF-8, UTF-16 LE/BE, or UTF-32 LE/BE; UTF-8 is the default.
- Enable or disable BOM output; it is disabled by default.
- Set the frame-error threshold from `0.01` to `0.30` frames (default `0.15`).

CLI `convert` independently defaults to UTF-8 without BOM and accepts `--encoding` / `--bom`.

## Editing

**Time handling when deleting rows** either retains timestamps (default) or normalizes when the first row is deleted. **Frame display** can round values or show 1 to 6 decimals (3 by default); it changes display only.

## Appearance and about

Themes are built-in: `avalonia-default`, Solarized light/dark, Gruvbox light/dark, and Ayu light/mirage/dark. Select independent UI and monospace font families; unavailable saved families fall back to system defaults without modifying settings. The About section shows GPLv3+, repository, Avalonia, and .NET runtime information.

## Configuration location

`settings.json` is stored at `%LOCALAPPDATA%\ChapterTool\` on Windows, `~/Library/Application Support/ChapterTool/` on macOS, and `~/.local/share/ChapterTool/` on Linux. It contains `schemaVersion`, `application`, `theme`, and `font`. Daily logs are in its `logs/` subdirectory.
