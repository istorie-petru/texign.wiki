# Glossary and index

Commands are listed in the [Command reference](Command-reference#glossary-and-abbreviations).
This page covers how they work in practice.

## Glossary and abbreviations

Keep one file per project, say `termeni.bib`. Terms and abbreviations share it.

```bibtex
@entry{sursa,
  name        = {sursă primară},
  plural      = {surse primare},
  description = {document produs în perioada studiată},
}
@entry{sfat,
  name        = {sfat domnesc},
  plural      = {sfaturi domnești},
  description = {consiliul domnului},
  sort        = {sfat},
}
@abbreviation{onu,
  short = {ONU},
  long  = {Organizația Națiunilor Unite},
}
```

| Field | Required | Meaning |
|---|---|---|
| key (`sursa`) | yes | what you write in `\term{sursa}` |
| `name` | yes | the printed term |
| `description` | yes | the definition |
| `plural` | when used | for `\terms`; without it an "s" is appended |
| `sort` | no | a different sort key |
| `short`, `long` | yes, for `@abbreviation` | both forms |

Things to know:

- Only entries actually used are printed, unless you load with `\addterms[all]`.
- The page numbers after a term are links.
- `\abbr` gives "Organizația Națiunilor Unite (ONU)" on first use only.
- An unknown or not-yet-processed key prints as `??` in bold; `texign build`
  runs bib2gls, so check the spelling of the key.
- Inflected forms: write the form directly and record the use with `\glsdisp`:
  `\glsdisp{sursa}{sursei primare}`.
- The sort follows the main language. Romanian order is hand-defined because
  Java's collation places ș among the s words.

In a book the lists open as chapters, in an article as unnumbered sections.
`\printterms*` gives only the list:

```tex
\section{Termeni de reținut}
\printterms*
```

## Index

Mark the place, right after the word and with no preceding space:

```tex
Vasile Pârvan\index{Pârvan, Vasile} a săpat la Histria\index{Histria}.
```

A consistent form matters: `Iorga, Nicolae` and `Iorga, N.` are two entries.

| Syntax | Effect |
|---|---|
| `\index{a!b}` | sub-entry `b` under `a`; up to three levels |
| `\index{sort@print}` | sort as `sort`, print as `print`, also for formatting: `\index{Roma@\emph{Roma}}` |
| `\index{a\|see{b}}` | "a, vezi b" and no page |
| `\index{a\|seealso{b}}` | "vezi și b" |
| `\index{a\|textbf}` | bold page number for the main discussion |
| `\index{a\|(}`, `\index{a\|)}` | a page range |

Sorting uses upmendex with ICU rules for the main language. `\printindex` sets
two columns and adds an entry to the contents.

Tip: define a shorthand for repeated names.

```tex
\newcommand{\iorga}{Iorga\index{Iorga, Nicolae}}
```
