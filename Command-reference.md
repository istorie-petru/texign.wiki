# Command reference

Everything an author writes in a Texign document. Anything else is ordinary
LaTeX.

## The class

```latex
\documentclass[notes=foot, lang=ro, citations=academia]{texign-article}
\documentclass[sides=two, open=right]{texign-book}
```

| Option | Values |
|---|---|
| `notes` | `foot` (default), `margin`, `end` |
| `lang` | `ro` (default), `en` |
| `citations` | `academia` (default), `chicago`, `chicago-authordate`, `authordate`, `numeric` |
| `sides`, `open` | books only: `two` / `one`, `right` / `any` |

## Commands and environments

| Purpose | Command |
|---|---|
| Title | `\subject`, `\title`, `\subtitle`, `\author`, `\date`, `\maketitle` |
| Book structure | `\frontmatter`, `\maketitle` (own page; `\publishers`, `\dedication`), `\part`, `\chapter`, `\appendix`, `\backmatter` |
| Notes | `\note{...}`: margin column, footnotes or endnotes, by the class option |
| Images | `\image{file}{caption}`, `\image[body]{..}{..}`, `\image[wide]{..}{..}` |
| Image grid | `\begin{imagegrid}[cols]{caption} \gridimage{file}{caption} ... \end{imagegrid}` |
| Boxes | `definition`, `concept`, `example`, `remark`, `warning`, `summary`, `instructions` (optional `[title]`) |
| Sources | `\begin{source}{provenance} ... \end{source}` |
| Quotations | `\begin{quotation}[attribution] ... \end{quotation}` |
| Tables | booktabs rules as usual, `\head{..}` for header cells, `\structuredtable` for the T2 style |
| Wide material | `\texignwide{...}`: text and margin width |
| Acronyms | `\acronym{unesco}` |
| Citing | `\cite[page]{key}` before punctuation, `\cites[p]{k1}[p]{k2}`, `\textcite{key}`; `\addbibresource{file.bib}` |
| Compact reference | `\shortref[page]{key}` → "Schnapp 1996, p. 13-17" (tables, timelines; never a note) |
| Bibliography | `\printsources`: primary sources (`keywords = {primary}`) and secondary literature |
| Newspapers | `@article` with `entrysubtype = {newspaper}` |
| Glossary | `\addterms{termeni.bib}` (`\addterms[all]{…}` lists every entry); `\term{key}`, `\Term{key}`, `\terms{key}`; `\printterms` (`\printterms*` without heading) |
| Abbreviations | `@abbreviation` entries in the same file; `\abbr{key}` (first use "long (SHORT)"); `\printabbreviations` |
| Contents and lists | `\tableofcontents`, `\listoffigures`, `\listoftables` (margin images included) |
| Index | `\index{Pârvan, Vasile}`, `\printindex` (Romanian order) |
| Chronology | `\begin{timeline}[title] \event{1864}{title}{description} ... \end{timeline}`; `\eventsource{...}` |
| Comparison | `\begin{comparison}[caption]{Criterion}{A}{B}[C] \compare{row}{a}{b}[c] ... \end{comparison}` |
| Lists | `itemize`, `enumerate`, `description` (labels in sans on their own line) |

## The `texign` command

| Command | Effect |
|---|---|
| `texign new article NAME` | start `NAME.tex` from a template |
| `texign build FILE.tex` | the [build sequence](Build-sequence) |
| `texign watch FILE.tex` | rebuild on every save (needs `inotify-tools`) |
| `texign clean FILE.tex` | remove `.texign/` (keeps the PDF) |
| `texign doctor` | check the toolchain and run the test build |
| `texign version` | the installed version |
| `texign update` | same as `texign-update` |
