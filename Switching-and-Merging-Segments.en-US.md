# Switching and Merging Segments

XML, Matroska, MPLS, IFO, and some media sources can contain multiple Editions, Titles, or segments. After loading, choose the active chapter set with the selector at the top.

## Switch quickly

- `PageUp` / `PageDown`: previous or next entry
- `Ctrl+1` through `Ctrl+9`: entries 1 through 9
- `Ctrl+0`: entry 10

These shortcuts do not run while text or numeric inputs are focused.

## Merge segments

**Merge** is available only for MPLS and DVD IFO sources with multiple segments. Right-click the top selector or chapter table and choose it. Each following segment is offset by the previous segment's end so that timestamps remain continuous. Choose Merge again to leave the merged view and return to individual segments. Save or preview first if you need the merged result.

## Append another MPLS

When the current source contains MPLS, right-click **Load** and choose **Append and merge MPLS**, then select another `.mpls`. The new chapters are appended to the current result. For command-line selection, use `inspect` followed by `--group-index`, `--entry-index`, or `--entry-id` in `convert`.
