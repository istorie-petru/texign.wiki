# Architecture

LuaLaTeX only. KOMA-Script is the base of the article and book classes;
internal code is expl3 with the prefix `texign`; author commands are short
and unprefixed. Every visual value is recorded in `DECISIONS.md`.

| File | Role |
|---|---|
| `texign-options.sty` | shared keys (`lang`, `notes`, `citations`), loaded before `\LoadClass` |
| `texign-core.sty` | colours, fonts (IBM Plex by file name), babel ini locales, the Romanian, English and French strings |
| `texign-layout.sty` | geometry per note mode, headings, page styles, title block |
| `texign-notes.sty` | `\note`, `\image`, `imagegrid`, the margin stack (two runs, zref-savepos) |
| `texign-blocks.sty` | boxes, sources, quotations, captions, T1/T2 tables |
| `texign-biblio.sty` | biblatex profiles; the academia details in `texign-biblio-academia.def` |
| `texign-glossary.sty` | glossaries-extra + bib2gls, with a custom Romanian sort rule |
| `texign-structures.sty` | timeline (TikZ, two passes) and comparison |
| `texign-index.sty`, `texign.ist` | imakeidx sorted by upmendex (ICU, Romanian) |
| `texign-exercises.sty` | exercises, questions, answers, points |
| `texign-french.lua` | French punctuation spacing, at the node level |
| `texign-article.cls`, `texign-book.cls`, `texign-worksheet.cls` | the classes |

Tools: `tools/texign-build` is the build sequence, `tools/texign` the author
command, `scripts/texign-ctl` the installer, `tools/release-check` the
version check.

## Load order

Each class reads its options through `texign-options`, loads the KOMA class, and
then the packages in order: core, layout, notes, blocks, biblio, structures,
index, hyperref, glossary; the worksheet adds exercises.

## How the margin stack works

`\note` and margin images are typeset into boxes when called, so that citations
and counters behave as in the text, and only placed when the page ships out.
Each item records its page; quotation attributions also record a height and
are anchored. At shipout two passes run for that page: anchors and barriers
first, then flowing items from the top, skipping the occupied intervals. Items
that do not fit carry to the next page. Positions come from the previous run,
so two runs are needed.

## Adding a user-visible string

Add the key to all three tables in `texign-core.sty`, and if babel prints it, a
line in the `\__texign_caption:nnn` list. Then document it in the
[Command reference](Command-reference#texignstringkey).

## Adding a language

A code in `\texign_lang:n`; a line in the babel table and in the `\clist_map`s; a
string table; `sortlocale` in `texign-biblio.sty`; a sort value in `\addterms`;
an `.ist` file; biblatex strings in `texign-biblio-academia.def`.

## Tests

`tests/smoke.sh` builds the examples, compares citations and glossary order with
expected text, and checks overflow, strings and installs. It must print only
`ok` lines.

## Known constraints

- The kernel `ypos` property records 0 under LuaLaTeX (TL 2026): margin
  positions use zref-savepos.
- Plex has no small caps (use `\acronym`); Libertinus Mono lacks ș/ț.
- Booktabs rule macros must stay plain expandable macros (`\noalign`).
- Margin items and endnotes are typeset into boxes when called and placed
  at shipout.
- upmendex runs with `openout_any=a` because `.texign/` is a dot directory.
