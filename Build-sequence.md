# The build sequence

`texign build FILE.tex` always runs the same, visible sequence:

```
texign build article.tex
  1. LuaLaTeX — first pass                  ok
  2. Biber — bibliography                   ok (6 entries)
  4. LuaLaTeX — pass 2 (references, margin) ok
  → article.pdf, 2 pages, 8.2 s (3 warnings in .texign/article.log)
```

1. **LuaLaTeX, first pass**: reads the document and writes citations,
   labels and margin positions to the auxiliary files.
2. **Biber**: only if the document has a bibliography.
3. **bib2gls**: only if the document has a glossary or abbreviations (needs
   Java); **upmendex**: only if it has an index.
4. **LuaLaTeX, further passes**: until labels, citations and margin
   positions stop changing (at most four more passes).

Auxiliary files go to `.texign/` next to the document; the PDF goes next to
the document. On an error the build stops and shows the first LaTeX error
with its file and line. `texign clean FILE.tex` removes `.texign/`.

## What each file in `.texign/` is

| File | Written by | Holds |
|---|---|---|
| `.log` | LuaLaTeX | full log: warnings and errors |
| `.aux` | LuaLaTeX | labels, citations, page data |
| `.bcf`, `.bbl`, `.blg` | biblatex, Biber | request, result, log of the bibliography |
| `.glstex`, `.glg` | bib2gls | glossary entries and its log |
| `.idx`, `.ind` | LuaLaTeX, upmendex | raw and sorted index |
| `.toc`, `.lof`, `.lot` | LuaLaTeX | contents lists |
| `biber.out`, `bib2gls.out`, `upmendex.out` | the build | tool messages |

## Why several passes

LaTeX reads a document once, from the top, so it can only use what it has
already seen. A reference to a later page needs a pass to record the page and
another to print it. Margin notes and the timeline's connecting line depend on
positions from a previous pass. A later pass can also move the text (a reference
"?" becoming "12" changes a line), so the build repeats until the auxiliary
files stop changing, five passes at most; beyond that it prints a warning.

## Running tools by hand

Avoid it where possible, but for diagnosis:

```bash
lualatex --output-directory=.texign eseu.tex
biber --input-directory=.texign --output-directory=.texign eseu
```

Editors that call latexmk themselves can use the `.latexmkrc` in the
repository, but only `texign build` runs bib2gls and upmendex.
