# Packages

## What Texign loads

You do not need `\usepackage` for any of these.

| Package | Provides |
|---|---|
| KOMA-Script (`scrartcl`, `scrbook`, `scrlayer-scrpage`) | classes, headings, page styles |
| `fontspec`, `unicode-math` | fonts |
| `babel`, `csquotes` | languages, `\enquote` |
| `microtype` | letter protrusion and font expansion |
| `geometry` | page layout |
| `xcolor`, `colortbl` | colour, table colour |
| `graphicx`, `subcaption`, `caption` | images, captions |
| `booktabs`, `array`, `longtable` | tables |
| `tcolorbox`, `tikz` | boxes, timeline |
| `enumitem`, `multicol`, `needspace` | lists, columns, space control |
| `biblatex` + style | citations |
| `glossaries-extra`, `imakeidx` | glossary, index |
| `hyperref`, `xurl`, `bookmark` | links, breaking URLs |
| `amsmath`, `etoolbox`, `xparse`, `verbatim` | maths, programming, verbatim |

## Worth adding for a specific need

| Need | Package |
|---|---|
| Underline that breaks, strike-through, highlight | `luacolor`, then `lua-ul` |
| Table with stretching columns | `tabularx` |
| Cell across rows | `multirow` |
| Figure exactly here | `float` (`[H]`) |
| Keep floats within a section | `placeins` |
| Text wrapped around an image | `wrapfig` |
| Insert PDF pages | `pdfpages` |
| Code highlighting | `listings` |
| Units | `siunitx` |
| Total pages | `lastpage` |
| Drafts: comments in the margin | avoid `todonotes` in margin mode |

Put them after `\documentclass` and before `\begin{document}`.

## Avoid

| Package or command | Why |
|---|---|
| `fontenc`, `inputenc` | unnecessary under LuaLaTeX, can harm |
| another `geometry` call | breaks the margin column's values |
| `parskip` | block paragraphs are already set |
| `natbib`, `\bibliography` | use biblatex through `\addbibresource` |
| `titlesec`, `fancyhdr` | conflict with KOMA-Script |
| `hyperref` again | already loaded, with its options |
| `\marginpar` | Texign manages the column |
| `ulem` with default options | changes `\emph` to underline; if needed, load with `[normalem]` |

## External tools

| Tool | Used for | Needed when |
|---|---|---|
| LuaLaTeX | compiling | always |
| Biber | bibliography | the document has citations |
| bib2gls + Java | glossary | the document has terms |
| upmendex | index | the document has `\index` |
| `inotify-tools` | `texign watch` | only for watch |
| `pdfinfo` (poppler) | page count in the build summary | optional |
