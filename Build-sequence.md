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

Editors that call latexmk themselves can use the `.latexmkrc` in the
repository, but only `texign build` runs bib2gls and upmendex.
