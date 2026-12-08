---
"@common-fns/js": patch
---

Fix the single-unit-grapheme fast-path regex used by `getGraphemeLength`
and `truncate`. Its second character range started at U+0020, which
overlapped the printable-ASCII range and wrongly matched DEL and the C1
control characters (U+007F–U+009F). The range now starts at U+00A0, so
those control characters correctly fall through to `Intl.Segmenter`.
Output is unchanged for all previously-handled text.
