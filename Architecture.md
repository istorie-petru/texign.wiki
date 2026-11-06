# Architecture

LuaLaTeX only. KOMA-Script is the base of the article and book classes;
internal code is expl3 with the prefix `texign`; author commands are short
and unprefixed. Every visual value is recorded in `DECISIONS.md`.

| File | Role |
|---|---|
| `texign-options.sty` | shared keys (`lang`, `notes`, `citations`), loaded before `\LoadClass` |
| `texign-core.sty` | colours, fonts (IBM Plex by file name), babel ini locales, the Romanian and English strings |
| `texign-layout.sty` | geometry per note mode, headings, page styles, title block |
| `texign-notes.sty` | `\note`, `\image`, `imagegrid`, the margin stack (two runs, zref-savepos) |
| `texign-blocks.sty` | boxes, sources, quotations, captions, T1/T2 tables |
| `texign-biblio.sty` | biblatex profiles; the academia details in `texign-biblio-academia.def` |
| `texign-glossary.sty` | glossaries-extra + bib2gls, with a custom Romanian sort rule |
| `texign-structures.sty` | timeline (TikZ, two passes) and comparison |
| `texign-index.sty`, `texign.ist` | imakeidx sorted by upmendex (ICU, Romanian) |
| `texign-article.cls`, `texign-book.cls` | the classes |

Tools: `tools/texign-build` is the build sequence, `tools/texign` the author
command, `scripts/texign-ctl` the installer, `tools/release-check` the
version check.

## Known constraints

- The kernel `ypos` property records 0 under LuaLaTeX (TL 2026): margin
  positions use zref-savepos.
- Plex has no small caps (use `\acronym`); Libertinus Mono lacks ș/ț.
- Booktabs rule macros must stay plain expandable macros (`\noalign`).
- Margin items and endnotes are typeset into boxes when called and placed
  at shipout.
- upmendex runs with `openout_any=a` because `.texign/` is a dot directory.
