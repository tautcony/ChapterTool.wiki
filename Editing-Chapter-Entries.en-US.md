# Editing Chapter Entries

The main table contains chapter number, timestamp, title, and frames. Double-click a timestamp, title, or frame cell, or select it and press `F2`, to edit it.

## Insert and delete

Press `Insert` or choose **Insert** from the table menu to insert a `00:00:00.000` entry named `New Chapter` before the selected row; without a selection it is appended. Select one or more row headers and press `Delete` to remove entries. Chapter numbers are renumbered automatically.

**Settings > Editing > Time handling when deleting rows** controls timestamp behavior. The default retains remaining timestamps. With normalization, deleting the first row moves the new first non-separator chapter to zero while retaining relative intervals.

## Edit frames

When editing a frame cell, the first integer in the input is converted to a timestamp using the current valid frame rate. Invalid frame rates or input without an integer are ignored. Frame display precision is configured in **Settings > Editing > Frame display**.

## Other context-menu actions

- **Merge** is available for sources with multiple MPLS/IFO segments.
- **Open related media** is available when the source supplies a media path.
- **Generate Zones** generates `--zones begin,end,` text for selected or all chapters.
- **Shift frames forward** moves all timestamps; negative values move them later and entries before zero are removed.
- **Preview** opens the final text for the active output format.

Use the refresh button in the upper-right corner to refresh projected display options. See [Editing Timestamps](Editing-Timestamps.en-US) and [Editing Chapter Names](Editing-Chapter-Names.en-US) for batch operations.
