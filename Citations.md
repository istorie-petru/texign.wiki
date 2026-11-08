# Citations

One `.bib` file, one class option. Writing `\cite` does not depend on the
convention, so you can change it without touching the text.

| `citations=` | Convention | A citation looks like |
|---|---|---|
| `academia` (default) | Romanian Academy norms, after *Sistem de citare și referințe, conform normelor Academiei Române* (Editura Universității din Oradea, 2024) | note: N. Iorga, *Titlu*, București, Editura, 1928, p. 45. |
| `chicago` | Chicago notes and bibliography (biblatex-chicago) | note |
| `chicago-authordate` | Chicago author-date | (Iorga 1928, 45) |
| `authordate` | generic author-date (biblatex-ext) | (Iorga 1928, p. 45) |
| `numeric` | numbered | [3, p. 45] |

## Writing citations

`\cite` always goes **before** the punctuation. Texign does the rest: with notes
the mark moves after the punctuation, inline styles get a space.

```tex
Școala era gratuită\cite[31]{lege1864}.
```

| Form | Meaning |
|---|---|
| `\cite{key}` | no page |
| `\cite[45]{key}` | page 45; "p." is added |
| `\cite[45-50]{key}` | a range |
| `\cite[passim]{key}` | text after the reference |
| `\cite[Cf.][35]{key}` | text before, then page |
| `\cite[Cf.][]{key}` | text before, no page |
| `\cites[Cf.][35]{a}[12]{b}` | several sources in one note |
| `\autocites[35]{a}[12]{b}` | several sources, `authordate` and `numeric`; type a space before it |
| `\textcite[45]{key}` | the author as part of the sentence |
| `\shortref[13]{key}` | "Schnapp 1996, p. 13", never a note |

Do not wrap `\cite` in `\note`. Note citations already follow the `notes=` mode:
margin column, foot or end. If you do need a note of your own containing a
source, use `\note{Text, \fullcite{key}.}`.

## The bibliography

`\printsources` prints one heading, then "Surse primare" and "Literatură
secundară" if any entry has `keywords = {primary}`, otherwise a single list.
For an arbitrary list, use biblatex directly:

```tex
\printbibliography[keyword=primary, title={Documente}]
```

Only cited entries appear; to list others use `\nocite{key}` or `\nocite{*}`.

## The academia profile

- First citation in full: "Given Family, *Title*, vol., place, publisher,
  year, p.". Studies in periodicals and collective volumes: "…, în *Revista
  istorică*, VIII, 1995, nr. 9-10, p. 671-677".
- Repeats: *Ibidem*, *Idem*, "Family, *Title or short title*, p.". In books
  every chapter starts again with the full citation.
- Newspapers: "*Gazeta Transilvaniei*, XC, nr. 33 din 1 aprilie 1925".
- Online sources: address and date of access.
- No year: "f. a." ("n.d." in English, "s.d." in French).
- Bibliography: alphabetical in the document's language, "Family, Given, …".

Deliberate deviations from the norms: dates are always in full ("3 noiembrie
2004"), and a cited article shows the cited page rather than its full range.
`tests/academia/` reproduces the examples of the norms and runs on every
change.

## Entries

```bibtex
@book{iorga1928,
  author     = {Iorga, Nicolae},
  title      = {Istoria învățământului românesc},
  shorttitle = {Istoria învățământului},
  volume     = {I},
  location   = {București},
  publisher  = {Casa Școalelor},
  date       = {1928},
}
@article{paiusan1995,
  author  = {Păiușan, Robert},
  title   = {Începuturile transporturilor feroviare în Balcani},
  journal = {Revista istorică},
  volume  = {VIII},
  number  = {9-10},
  date    = {1995},
  pages   = {671-677},
}
@incollection{michelson1995,
  author    = {Michelson, Paul E.},
  title     = {Semnificația Memorandului},
  booktitle = {David Prodan – puterea modelului},
  editor    = {Pop, Ioan-Aurel},
  location  = {Cluj-Napoca},
  publisher = {Fundația Culturală Română},
  date      = {1995},
  pages     = {250-257},
}
@article{gazeta1925,
  entrysubtype = {newspaper},
  journal      = {Gazeta Transilvaniei},
  volume       = {XC},
  number       = {33},
  date         = {1925-04-01},
}
@online{muzeu,
  title   = {Canadian War Museum},
  url     = {https://www.warmuseum.ca},
  urldate = {2004-11-03},
}
@legislation{lege1864,
  title    = {Legea instrucțiunii publice},
  date     = {1864-11-25},
  location = {București},
  keywords = {primary},
}
@report{raport1872,
  author      = {Popescu, Ion},
  title       = {Raport asupra școalelor rurale},
  type        = {raport de revizor școlar},
  institution = {Ministerul Instrucțiunii},
  date        = {1872},
  keywords    = {primary},
}
```

| Entry type | For |
|---|---|
| `@book` | volumes |
| `@article` | periodicals; `entrysubtype={newspaper}` for newspapers |
| `@incollection` | a chapter in an edited volume |
| `@inbook`, `@inproceedings`, `@thesis`, `@unpublished` | as named |
| `@online` | web pages |
| `@report` | reports, institutional documents |
| `@legislation`, `@legal`, `@archive` | laws, legal and archival documents. Treated as plain documents |
| `@misc` | anything else |

| Field | Notes |
|---|---|
| `author`, `editor` | "Family, Given"; several joined with ` and ` |
| `date` | `1928`, `1925-04`, `1925-04-01`, or a range `1848/1849` |
| `location` | place of publication |
| `shorttitle` | used on repeat citations |
| `volume`, `number`, `pages` | Roman or Arabic as they should print |
| `keywords` | `primary` separates primary sources |
| `langid` | `english` or `french` for correct capitalisation and hyphenation of an entry in a foreign language |

Wrap in braces what must not be recapitalised: `title = {The {Black} {Sea}}`.
Group authors go in double braces: `author = {{Academia Română}}`.
