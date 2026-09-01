# Editing Timestamps

## Edit one timestamp

Double-click a timestamp, or select it and press `F2`. Enter a value such as `HH:MM:SS.mmm`. Unparseable values or values over 24 hours produce diagnostics. You can also edit the Frames column; its first integer is converted using the active frame rate.

## Shift all chapters by frames

Choose **Shift frames forward** from the table menu and enter a frame count. Positive values move chapters earlier, negative values later. Entries before `00:00:00.000` are removed. Conversion uses the active frame rate; see [Frame Rates and Frame Counts](Frame-Rates-and-Frame-Counts.en-US).

## Lua batch expressions

The bottom **Expression** control calculates a new start time for each non-separator chapter. Enable **Use** to apply it during table refresh, preview, and save. A single expression may omit `return`:

```lua
math.max(0, t - 60)
```

For multi-line code:

```lua
local offset_seconds = 1.5
return t + offset_seconds
```

Available context includes `t` (seconds), `fps`, `index`, `count`, the current `chapter`, and the one-based `chapters` table. Each chapter object has `number`, `time`, `name`, `frames`, `index`, `count`, and `fps`. Lua `math`, `string`, and `table` libraries are available, along with helpers including `abs`, `ceil`, `floor`, `max`, `min`, `pow`, `sqrt`, `round`, and `sign`.

Built-in presets include Identity, Offset seconds, Round to nearest frame, Half frame earlier, and Space consecutive chapters. A `.lua` file can be loaded with the file button. Execution is time-limited (about 500 ms); syntax/runtime errors, non-numeric results, and infinite results keep the original timestamp and report a warning. CLI `convert` also supports `--expression` and `--expression-preset`.
