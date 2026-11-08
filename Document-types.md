# Document types

| Class | For | Title | Top level | Sides |
|---|---|---|---|---|
| `texign-article` | articles, papers, essays, reports | block on page one | `\section` | one |
| `texign-book` | books, theses, manuals, course material | title page | `\part`, `\chapter` | two by default |
| `texign-worksheet` | worksheets, tests, activities | block plus Name / Class / Date / Score | `\section`, `exercise` | one |

All are A4, 10.5 pt, and share fonts, colours, boxes, tables, citations,
glossary and index.

## Article

```tex
\documentclass[notes=foot, lang=ro, citations=academia]{texign-article}
```

Typical order:

```tex
\maketitle
\begin{abstract} … \end{abstract}
\tableofcontents        % optional
\section{…}
…
\printsources
\printterms
\printindex
```

Choose `notes=margin` for readable, image-heavy essays; `notes=foot` for
submissions and norms-bound work; `notes=end` when notes would interrupt.

## Book

```tex
\documentclass[sides=two, open=right]{texign-book}
```

Skeleton, with chapters in separate files:

```tex
\documentclass{texign-book}
\addbibresource{surse.bib}
\addterms{termeni.bib}
\title{…} \author{…} \publishers{București, Editura X} \date{2026}
\dedication{Pentru …}

\begin{document}
\frontmatter
\maketitle
\tableofcontents
\addchap{Prefață}
\input{prefata}

\mainmatter
\part{Prima parte}
\chapter{Începuturi}
\input{cap1}

\appendix
\chapter{Documente}          % "Anexa A"

\backmatter
\printsources
\printterms
\printindex
\end{document}
```

| What differs from an article | Detail |
|---|---|
| Parts | own page, label "Partea I", large title |
| Chapters | start lower on the page, label "Capitolul 1", accent rule |
| Notes | restart with every chapter; with `notes=end`, printed at each chapter's end |
| Academia citations | every chapter starts again with the full citation, no *Ibidem* across chapters |
| Margin column | always on the outer side |
| Back matter | bibliography, glossary and index open as chapters |

## Worksheet

```tex
\documentclass[answers=hide]{texign-worksheet}
```

Structure: `\maketitle`, `instructions`, then `exercise` blocks with `questions`,
`choices`, answer spaces and `answer`. The total in the Score field is added up
from the exercises. See [Worksheets](Command-reference#worksheets) and the
student and teacher recipe in [Workflows](Workflows#one-worksheet-two-versions).

## Templates and examples

`texign new TYPE NAME` copies from
[`templates/`](https://github.com/istorie-petru/texign/tree/main/templates).
[`examples/`](https://github.com/istorie-petru/texign/tree/main/examples) has
complete documents: `article`, `showcase` (every component on a few pages),
`book` and `worksheet`.
