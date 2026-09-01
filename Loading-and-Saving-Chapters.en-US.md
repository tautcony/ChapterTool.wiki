# Loading and Saving Chapters

## Load

Load a file or BDMV directory with the **Load** button, drag a supported source into the window, or use `chaptertool inspect <path>` and `chaptertool convert <path> ...` on the command line. See [Supported Formats](Supported-Import-and-Export-Formats.en-US) for the full list. Progress is shown in the status bar and warnings or failures appear in Logs.

Right-click **Load** for **Reload**, which discards in-memory changes and rereads the current path (`Ctrl+R` / `F5`), and **Append and merge MPLS**, which appends another `.mpls` when the current data contains MPLS segments.

Sources with multiple Editions, Titles, or segments show a selector at the top. See [Switching and Merging Segments](Switching-and-Merging-Segments.en-US).

## Preview before saving

Output format, title mode, chapter-number offset, XML language, and Lua expression apply to both preview and save. Press `F11` or click the eye icon to inspect final text.

## Save

1. Choose an output format.
2. Configure titles, XML language, number offset, or an expression as needed.
3. Click **Save** or press `Ctrl+S`.

The destination is the default save directory from **Settings > General**, if configured; otherwise it is the loaded source directory. The file name uses the source base name and target extension, such as `movie.txt`. The desktop app has no one-off Save As command; configure the default directory instead. The CLI accepts `--output` for a one-time path.

See [Choosing an Output Format](Choosing-an-Output-Format.en-US) for format-specific options. GUI text encoding and BOM configuration are in **Settings > Output defaults**.
