# Supported Import and Export Formats

The following list reflects the registered runtime importers and the `formats` command.

## Import

| Source | Extension or path | Extra requirement |
| --- | --- | --- |
| OGM text chapters | `.txt` | None |
| Adobe Premiere Pro marker list | `.csv`, recognized `.txt` | None |
| Matroska Chapter XML | `.xml` | None |
| WebVTT | `.vtt` | None |
| CUE Sheet | `.cue` | None |
| Embedded FLAC/TAK CUE | `.flac`, `.tak` | None; ffprobe may still try media chapters when no embedded CUE is available |
| Blu-ray playlist | `.mpls` | None |
| Blu-ray directory | directory containing `BDMV/PLAYLIST` | None; managed parser |
| DVD | `.ifo` | None |
| HD-DVD | `.xpl` | None |
| Matroska container | `.mkv`, `.mka`, `.mks`, `.webm` | `mkvextract`, with `ffprobe` fallback when it cannot be launched |
| General media | `.mp4`, `.m4a`, `.m4v`, `.mov`, `.qt`, `.3gp`, `.3g2`, `.asf`, `.wmv`, `.wma`, `.mp3`, `.aac`, `.ogg`, `.oga`, `.ogv`, `.opus`, `.wav`, `.nut`, `.aa`, `.aax`, `.ffmetadata`, `.ffmeta` | `ffprobe`; some MP4 files can fall back to ATL.NET |

Text files are checked for Premiere marker tables before OGM parsing. XML Editions, Matroska Editions, and some disc sources can provide multiple chapter sets. Configure external-tool paths in [Settings](Settings.en-US), or leave them empty for discovery through `PATH` and standard platform locations.

## Export

| CLI format | Default extension | Purpose |
| --- | --- | --- |
| `txt` | `.txt` | OGM timestamps and titles |
| `xml` | `.xml` | Matroska Chapter XML |
| `qpf` | `.qpf` | QPFile keyframe list |
| `timecodes` | `.TimeCodes.txt` | Chapter start timestamps |
| `tsmuxer` | `.TsMuxeR_Meta.txt` | tsMuxeR metadata |
| `cue` | `.cue` | CUE Sheet |
| `json` | `.json` | Structured JSON |
| `vtt` | `.vtt` | WebVTT cue list |
| `celltimes` | `.txt` | Celltimes frame list |

XML supports a chapter language and CUE supports a source file name. QPFile and Celltimes require a valid frame rate. GUI encoding and BOM settings are configured in Settings; CLI `convert` defaults to UTF-8 without a BOM and can use `--encoding` and `--bom`.
