# Citations

One `.bib` file, one class option. `\cite` is always written **before** the
punctuation; with notes the mark moves after it, inline styles get a space.

| `citations=` | Convention |
|---|---|
| `academia` (default) | Romanian Academy norms, after *Sistem de citare și referințe, conform normelor Academiei Române* (Editura Universității din Oradea, 2024) |
| `chicago` | Chicago notes and bibliography (biblatex-chicago, CMOS 18) |
| `chicago-authordate` | Chicago author-date |
| `authordate` | generic author-date (biblatex-ext) |
| `numeric` | numbered references |

## The academia profile

- First citation in full: "Given Family, *Title*, vol., place, publisher,
  year, p.". Studies in periodicals and collective volumes: "…, în *Revista
  istorică*, VIII, 1995, nr. 9-10, p. 671-677".
- Repeats: *Ibidem*, *Idem*, "Family, *op. cit.*, p.", or "Family, short
  title, p." for an author with several works. In books every chapter
  starts again with the full citation.
- `\cite[Cf.][35]{key}`, `\cite[passim]{key}`.
- Newspapers: `@article` with `entrysubtype = {newspaper}` gives "…, XC,
  nr. 33 din 1 aprilie 1925". Online sources: URL and date of access.
  No year: "f. a.".
- Bibliography: alphabetical in Romanian order, "Family, Given, …".

Deliberate deviations from the norms: dates are always in full ("3 noiembrie
2004"), and a cited article shows the cited page rather than its full range.
`tests/academia/` reproduces the examples of the norms and runs on every
change.

## Primary sources

Mark primary entries with `keywords = {primary}`. `\printsources` prints
"Bibliografie" with "Surse primare" and "Literatură secundară".
`@legislation`, `@legal` and `@archive` entries are accepted.
