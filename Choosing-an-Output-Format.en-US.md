# Choosing an Output Format

The **Save format** control supports the following outputs.

| UI name | Default extension | Content |
| --- | --- | --- |
| TXT | `.txt` | OGM timestamps and titles |
| XML | `.xml` | Matroska Chapter XML |
| QPFile | `.qpf` | Keyframe list |
| TimeCodes | `.TimeCodes.txt` | Chapter start timestamps |
| TsmuxerMeta | `.TsMuxeR_Meta.txt` | tsMuxeR chapter list |
| CUE | `.cue` | CUE Sheet |
| JSON | `.json` | Structured chapter data |
| WebVTT | `.vtt` | WebVTT cue list |
| Celltimes | `.txt` | Frame-number Celltimes list |

The **XML language** selector is enabled only for XML; its default is in **Settings > Output defaults**. CUE uses the source file name as its media reference. QPFile and Celltimes depend on the active valid frame rate.

GUI text encoding and BOM are also set in Output defaults; the default is UTF-8 without a BOM and XML declarations use the selected encoding name. Preview with the eye icon or `F11`. `Alt+1` through `Alt+9` select the first nine formats and `Alt+0` selects the last. See [Supported Formats](Supported-Import-and-Export-Formats.en-US) for the complete capability matrix.
