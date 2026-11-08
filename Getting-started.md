# Getting started

This assumes Texign is [installed](Installing). `texign doctor` confirms it.

## 1. Create a document

```bash
mkdir eseu && cd eseu
texign new article eseu
```

This writes `eseu.tex` from the template. `article` can be replaced with `book`
or `worksheet`.

## 2. Write

A complete document:

```tex
\documentclass{texign-article}

\addbibresource{surse.bib}

\subject{Istorie modernă}
\title{Școala românească în secolul XIX}
\author{István}
\date{noiembrie 2026}

\begin{document}
\maketitle

\section{Legea din 1864}

Legea a făcut învățământul primar gratuit\cite[31]{lege1864}.
Aplicarea a fost însă lentă.\note{Mai ales în mediul rural.}

\begin{definition}[Revizor școlar]
Funcționar care inspecta școlile unui județ.
\end{definition}

\image{scoala}{O școală sătească}

\printsources
\end{document}
```

Line by line:

| Line | Purpose |
|---|---|
| `\documentclass{texign-article}` | the document type. Options go in `[…]`, e.g. `[notes=margin]` |
| `\addbibresource{surse.bib}` | where the references are |
| `\subject`, `\title`, `\author`, `\date` | what `\maketitle` prints |
| `\begin{document}` | the end of the settings, the start of the text |
| `\section{…}` | a numbered heading |
| a blank line | a new paragraph |
| `\cite[31]{lege1864}` | a citation of page 31, written before the punctuation |
| `\note{…}` | a note |
| `\begin{definition}…` | a [box](Command-reference#boxes) |
| `\image{…}{…}` | a picture; if the file does not exist yet, a placeholder |
| `\printsources` | the bibliography |

And `surse.bib`, next to it:

```bibtex
@legislation{lege1864,
  title    = {Legea instrucțiunii publice},
  date     = {1864-11-25},
  location = {București},
  keywords = {primary},
}
```

## 3. Build

```bash
texign build eseu.tex
```

The result is `eseu.pdf`; auxiliary files go to a hidden `.texign/` folder.
While writing, `texign watch eseu.tex` rebuilds on every save.

## 4. Change your mind

Texign's options are designed so that the text does not change:

| Instead of | Change only | Text stays the same because |
|---|---|---|
| footnotes | `[notes=margin]` | `\note` and `\image` adapt |
| Romanian Academy citations | `[citations=chicago]` | `\cite` adapts |
| Romanian labels | `[lang=en]` | labels come from the language table |

## Rules worth learning early

- Save as UTF-8, and type ă, â, î, ș, ț directly.
- `%`, `&`, `$`, `#`, `_` need a backslash: `\%`.
- Quotes: `\enquote{…}`, or type „ ” directly.
- Ranges use two hyphens: `1848--1849`.
- Non-breaking space: `p.~12`.
- `\cite` before the punctuation; `\note` after it.

## Next

[Command reference](Command-reference) for everything Texign offers;
[LaTeX reference](LaTeX-reference) for everything else.
