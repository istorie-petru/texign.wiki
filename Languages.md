# Languages

Texign supports Romanian, English and French. All three are always loaded, so a
document in one can quote another.

## Main language

`\documentclass[lang=fr]{texign-article}`

| What follows `lang=` | Example in Romanian |
|---|---|
| Generated names | Cuprins, Figura, Tabelul, Bibliografie, Capitolul, Anexa |
| Box and worksheet labels | Definiție, Exercițiul, Punctaj |
| Hyphenation | |
| Quotation marks from `\enquote` | „…” |
| `\today` | 8 noiembrie 2026 |
| Bibliography strings | vol., p., în, *Ibidem* |
| Sort order | bibliography, glossary, index |
| Decimal comma in points | 1,5 puncte |

The names come from Texign's own tables, not babel's defaults, so they stay
right after a language switch. All strings are listed under
[`\texignstring`](Command-reference#texignstringkey).

| | Romanian | English | French |
|---|---|---|---|
| figure | Figura | Figure | Figure |
| table | Tabelul | Table | Tableau |
| contents | Cuprins | Contents | Table des matières |
| bibliography | Bibliografie | Bibliography | Bibliographie |
| appendix | Anexa | Appendix | Annexe |
| exercise | Exercițiul | Exercise | Exercice |

## Passages in another language

`\inlang{en}{…}` within a sentence, `inlanguage` for paragraphs. They change
hyphenation, quotes and French spacing, and not the labels.

Marking matters even for a few words: a word hyphenated by the wrong rules is
the most common typographic error in mixed-language text. A title in the
bibliography is marked with the `langid` field.

## Romanian

Use the correct comma-below letters ș and ț (U+0219, U+021B), not the old
cedilla ş and ţ; IBM Plex has both, but they are different characters. Texign's
sorting treats the two alike, though text search does not.

Quotes: type „ ” or use `\enquote`.

## French

Typed spaces before `; : ! ?` and `»` and after `«` become non-breaking
automatically, and thin before `; ! ?`, so punctuation never starts a line. Just
type the normal space. This also works inside `\inlang{fr}{…}`.

## Hyphenation packages

| System | Romanian | French |
|---|---|---|
| Arch | `texlive-langeuropean` | `texlive-langfrench` |
| Debian/Ubuntu | `texlive-lang-european` | `texlive-lang-french` |

`texign doctor` shows what is missing. Exceptions: `\babelhyphenation[romanian]{Bră-tia-nu}`.

## Adding a language

Not an author-level option: it requires a string table, a babel locale, biblatex
strings and a sort rule. See [Architecture](Architecture).
