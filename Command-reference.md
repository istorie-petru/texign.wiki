# Command reference

Every option, command and environment that **Texign itself** adds or changes.
For standard LaTeX (bold, headings, spacing, lists, maths…) see the
[LaTeX reference](LaTeX-reference).

Conventions on this page: `[x]` is an optional argument, `{x}` a required one.
"Margin mode" means `notes=margin`.

**Contents:**
[Class options](#class-options) ·
[Title block](#title-block) ·
[Language](#language) ·
[Notes](#notes) ·
[Images](#images) ·
[Boxes](#boxes) ·
[Sources and quotations](#sources-and-quotations) ·
[Tables](#tables) ·
[Timelines](#timelines) ·
[Comparisons](#comparisons) ·
[Citations](#citations) ·
[Glossary and abbreviations](#glossary-and-abbreviations) ·
[Index](#index) ·
[Contents lists](#contents-lists) ·
[Worksheets](#worksheets) ·
[Layout helpers](#layout-helpers) ·
[Colours](#colours) ·
[The texign command](#the-texign-command) ·
[The texign-ctl command](#the-texign-ctl-command)

---

## Class options

```tex
\documentclass[notes=foot, lang=ro, citations=academia]{texign-article}
\documentclass[sides=two, open=right, notes=foot]{texign-book}
\documentclass[answers=hide, lang=ro]{texign-worksheet}
```

| Option | Values (default first) | Classes | Decides |
|---|---|---|---|
| `notes` | `foot`, `margin`, `end` | all | where notes go, and the page geometry |
| `lang` | `ro`, `en`, `fr` | all | main language: generated names, hyphenation, sorting |
| `citations` | `academia`, `chicago`, `chicago-authordate`, `authordate`, `numeric` | all | citation convention |
| `sides` | `two`, `one` | book | two-sided print layout, or one-sided |
| `open` | `right`, `any` | book | chapters open on odd pages only, or on any page |
| `answers` | `hide`, `show`, `end` | worksheet | what happens to the answers |

There is no paper or font-size option: every document is A4 at 10.5 pt, because
the identity depends on those values.

### `notes=`

| Value | Text width | Notes appear | `\image` by default |
|---|---|---|---|
| `foot` | 150 mm | at the foot of the page | in the text, centred |
| `margin` | 118 mm + 8 mm gap + 42 mm column | numbered, stacked from the top of the column | in the margin column |
| `end` | 150 mm | at the end of the document (books: of each chapter) | in the text, centred |

Two-sided books place the margin column on the outer side. Without a column
their margins are 26 mm inner and 34 mm outer.

### `lang=`

Accepted spellings, in any letter case: `ro`, `romanian`, `romana`, `română`,
`româna`; `en`, `english`, `engleza`, `engleză`; `fr`, `french`, `francais`,
`français`, `franceza`, `franceză`. Anything else stops with
`Unknown language`. See [Languages](Languages).

### `citations=`

Explained with examples on the [Citations](Citations) page.

### `sides=` and `open=`

`sides=one` is for reading on a screen or printing on one side; the margin
column stays on the right. `open=any` removes the blank pages that `open=right`
adds before chapters.

### `answers=`

| Value | `answer` env | Answer spaces | `\blank` | `\correct` |
|---|---|---|---|---|
| `hide` | dropped | printed | empty rule | looks like `\choice` |
| `show` | green box, in place | removed | answer, underlined | bold, in accent |
| `end` | collected on a last page | printed | empty rule; **not collected** | its letter is collected |

### `\texignsetup{key=value}`

Sets the same keys from the preamble. Only `answers` is useful there:
`notes`, `lang` and `citations` are read while the class loads, so they must
be class options.

```tex
\documentclass{texign-worksheet}
\texignsetup{answers=show}
```

---

## Title block

| Command | Meaning |
|---|---|
| `\subject{label}` | small, tracked accent label above the title (course, unit, type) |
| `\title{…}` | title |
| `\subtitle{…}` | subtitle, muted |
| `\author{…}` | author(s); write several as plain text |
| `\date{…}` | date as text; `\date{}` for none. **If omitted, today's date is printed** |
| `\publishers{…}` | book only: bottom of the title page, e.g. place and publisher |
| `\dedication{…}` | book only: italic, on its own page |
| `\maketitle` | prints it |

All are given in the preamble or before `\maketitle`.

What `\maketitle` does per class:

| Class | Result |
|---|---|
| `texign-article` | a block on the first page, closed by an accent rule across text and margin |
| `texign-book` | a title page (30 pt title, accent rule, publisher and date at the foot), then the dedication page if any. Put it after `\frontmatter` |
| `texign-worksheet` | the article block plus a line with Name, Class, Date, Score. The Score shows the total, e.g. `/ 20`, from the second pass on |

```latex
\subject{Istorie medievală}
\title{Marco Polo și Europa}
\subtitle{O lectură critică}
\author{István}
\date{8 noiembrie 2026}
\maketitle
```

### `abstract` environment

Small, muted sans text at text width, with **no heading**: if you want the word
"Rezumat", write it inside. It is one unbreakable block, so keep it under a
page.

```latex
\begin{abstract}
Articolul discută receptarea relatării lui Marco Polo.
\end{abstract}
```

---

## Language

### `\inlang{language}{text}`

A short passage in another language inside a paragraph. Hyphenation, quotes
and French spacing follow that language. Any spelling accepted by `lang=` is
accepted here.

```latex
Termenul \inlang{fr}{longue durée} vine de la Braudel.
```

### `inlanguage` environment

The same, for whole paragraphs.

```latex
\begin{inlanguage}{en}
This paragraph is hyphenated by English rules.
\end{inlanguage}
```

Neither changes generated labels: a `definition` box inside `\inlang` still
says "Definiție", because labels follow the document's main language.

### `\texignstring{key}`

Prints a localised word in the document's main language; it is what the classes
use themselves. Useful in your own headings and macros.

| Group | Keys |
|---|---|
| Boxes | `definition`, `concept`, `example`, `remark`, `warning`, `summary`, `instructions`, `source` |
| Structure | `notes`, `figure`, `table`, `chapter`, `part`, `appendix`, `page`, `abstract`, `contents`, `listfigures`, `listtables` |
| Apparatus | `bibliography`, `references`, `primary`, `secondary`, `glossary`, `abbreviations`, `chronology`, `index`, `see`, `seealso` |
| Worksheets | `exercise`, `question`, `answer`, `answers`, `activity`, `name`, `class`, `date`, `score`, `point`, `points` |

```latex
\section*{\texignstring{chronology}}
```

French punctuation spacing is automatic: see [Languages](Languages).

---

## Notes

### `\note{text}`

The single note command for all three modes: write `\note` and change `notes=`
later without touching the text. The mark goes **after** the punctuation.

```latex
Arhiva a fost distrusă în 1944.\note{Vezi raportul din același an.}
```

| Mode | Behaviour |
|---|---|
| `foot` | an ordinary KOMA footnote in muted sans |
| `margin` | numbered in the column, stacked from the top of the page; what does not fit continues on the next page, with a warning in the log |
| `end` | a number in the text; the texts are collected for `\printnotes` |

Numbering restarts with every chapter in books.

Limits:

- **No blank lines** inside `\note`: you will get `Paragraph ended before \note code was complete`. Use `\newline` if you need a line break.
- Citations inside a note work, and with note-based styles `\cite` already makes a note: do not wrap it in `\note`.
- Inside a box, `\note` works in `foot` mode and the text reaches the foot of the page.
- Not inside a moving argument such as `\section{…}` or `\caption{…}`.

### `\printnotes`

Only for `notes=end`. Prints "Note" as an unnumbered section with everything
collected so far, then empties the list. It runs by itself at the end of the
document and, in books, before each chapter, so call it only if you want the
notes **earlier**, for example before the bibliography:

```tex
\printnotes
\printsources
```

---

## Images

### `\image[placement]{file}{caption}`

| Argument | Meaning |
|---|---|
| `placement` | `auto` (default), `body` or `wide` |
| `file` | path relative to the document, extension optional |
| `caption` | caption; may contain `\label{…}` |

| Placement | `notes=margin` | `notes=foot` or `end` |
|---|---|---|
| `auto` | in the margin column, not a float, caption below | a float in the text: 60 % of the line width, centred, height capped at 28 % of the text height |
| `body` | a float at text width, height cap 45 % | a float at text width, height cap 45 % |
| `wide` | a float across text + margin, height cap 45 % | same as `body` |

Consecutive `\image` calls in `auto` placement (blank lines between them do not
matter) form **one row** of up to three, wrapping after that. Each keeps its own
figure number and caption. To keep two images in separate rows, put `\relax`
between them.

A missing file becomes a grey labelled box, so drafts still compile. Check the
log before printing.

```latex
\image{plan-cetate}{Planul cetății\label{fig:plan}}

\image{sat-a}{Satul în 1900}
\image{sat-b}{Satul în 1950}

Vezi figura~\ref{fig:plan}.

\image[wide]{harta}{Harta drumurilor comerciale}
```

Formats: PDF, PNG and JPEG. Because `body` and `wide` are floats, they can move
to the next page; refer to them by `\ref`, not as "the image below".

### `imagegrid` environment and `\gridimage{file}{caption}`

```tex
\begin{imagegrid}[columns]{main caption}
  \gridimage{file}{sub-caption}
\end{imagegrid}
```

Several images that form **one figure**, labelled (a), (b)… under one number.
`columns` is 2 by default. It always stays in the text, even in margin mode.
The sub-caption is required but may be empty, leaving just "(a)". Height per
image is capped at 28 % of the text height.

```latex
\begin{imagegrid}[3]{Trei faze ale săpăturii\label{fig:faze}}
  \gridimage{faza-1}{Secțiunea inițială}
  \gridimage{faza-2}{Nivelul medieval}
  \gridimage{faza-3}{}
\end{imagegrid}
```

| You want | Use |
|---|---|
| independent images, each with a number | consecutive `\image` |
| parts of a single figure | `imagegrid` |
| a figure with special `\includegraphics` settings | a plain `figure` environment ([LaTeX reference](LaTeX-reference#figures-and-floats)) |

---

## Boxes

```tex
\begin{definition}[optional title] … \end{definition}
```

| Environment | Label (ro) | Colour | Typical use |
|---|---|---|---|
| `definition` | Definiție | accent | what a term means |
| `concept` | Concept | accent | an idea to retain |
| `summary` | Rezumat | accent | a section recap |
| `example` | Exemplu | green | a worked case |
| `remark` | Notă | grey | a side comment |
| `instructions` | Instrucțiuni | grey | what the reader must do |
| `warning` | Atenție | amber | a common error |

All have a coloured bar and a light tint, small text, and can break across
pages. The label runs in at the start of the text: "Definiție · Title."
Footnotes (and `\note` in foot mode) inside a box go to the page foot, not into
the box.

```latex
\begin{definition}[Sursă primară]
Document produs în perioada studiată.
\end{definition}

\begin{warning}
Nu confundați data documentului cu data copiei.
\end{warning}
```

---

## Sources and quotations

### `source` environment

```tex
\begin{source}{provenance} text \end{source}
```

An extract from a primary source: brown bar, provenance in sans on its own
line, the text in italics. The provenance is required. It can break across
pages.

```latex
\begin{source}{Cronica lui Ureche, cap. 3}
Acest Ștefan-vodă au fost om nu mare de stat.
\end{source}
```

### `quotation` environment

Replaces LaTeX's own. Slightly smaller, with a left indent.

```tex
\begin{quotation}[attribution] text \end{quotation}
```

The attribution appears in the margin, level with the first line, in margin
mode; otherwise right-aligned below the text with a dash. It is optional, and
may contain plain text or `\shortref`, but not `\cite`.

```latex
\begin{quotation}[Marc Bloch]
Istoria este știința oamenilor în timp.
\end{quotation}
```

For short quotations in a sentence use `\enquote{…}` (csquotes), which picks the
marks for the current language.

---

## Tables

Write an ordinary `table` + `tabular` with booktabs rules. Texign restyles the
result; there are no vertical lines.

| Command | Where | Effect |
|---|---|---|
| `\toprule`, `\midrule`, `\bottomrule` | between rows | restyled rules |
| `\head{text}` | in a header cell | sans semibold (accent after `\structuredtable`) |
| `\structuredtable` | in `table`, before `tabular` | switches to the T2 look: looser rows, faint alternating background, accent headers |
| `\headerrow` | first thing in a row | tints that row (T2) |
| `\condensed` | declaration, inside a group or cell | IBM Plex Sans Condensed, for narrow columns |

A `table` sets its contents in `\small`. The caption goes above or below as you
write it.

**T1**, the default:

```latex
\begin{table}[htbp]
  \caption{Populația orașelor}
  \begin{tabular}{lr}
    \toprule
    \head{Oraș} & \head{Locuitori} \\
    \midrule
    Iași & 1000 \\
    Cluj & 2000 \\
    \bottomrule
  \end{tabular}
\end{table}
```

**T2**, for dense or comparative data:

```latex
\begin{table}[htbp]
  \structuredtable
  \caption{Școli în 1864}
  \begin{tabular}{lrr}
    \headerrow \head{Județ} & \head{Școli} & \head{Elevi} \\
    Dolj & 12 & 480 \\
    Vâlcea & 9 & 310 \\
    \bottomrule
  \end{tabular}
\end{table}
```

Do not put `\note` or `\cite` with a note-based style in a table cell, where
the note can get lost. Use `\shortref`, or put the citation in the caption's
surrounding text. For multi-page tables see
[LaTeX reference](LaTeX-reference#tables).

### `\acronym{text}`

Capitals with light tracking, as IBM Plex has no small caps. It uppercases its
argument itself.

```latex
\acronym{onu} și \acronym{unesco}
```

---

## Timelines

```tex
\begin{timeline}[title]
  \event{date}{title}{description}
\end{timeline}
```

Dates in an accent column at right, a dot per event, joined by an accent line,
title and description beside it.

| Form | Heading above the timeline |
|---|---|
| no `[…]` | none |
| `[]` | the word "Cronologie" |
| `[Title]` | "Cronologie · Title" |

`\event` always takes three arguments; title or description can be empty. Long
dates wrap inside their 21 mm column. An event never splits; a timeline can
break between events, and the line stops at the page end. The connecting line
needs a second pass, which `texign build` provides.

`\eventsource{…}` goes at the end of a description: the source, flush right on
that line when it fits, otherwise on the next.

```latex
\begin{timeline}[Învățământul românesc]
  \event{1864}{Legea instrucțiunii publice}{Învățământ primar obligatoriu și gratuit.}
  \event{1866--1914}{Domnia lui Carol I}{}
  \event{sf. sec. XIX}{}{Reforma lui Spiru Haret \eventsource{\shortref[139]{schnapp1996}}}
\end{timeline}
```

---

## Comparisons

```tex
\begin{comparison}[caption]{criterion heading}{A}{B}[C]
  \compare{criterion}{a}{b}[c]
\end{comparison}
```

A T2 table with a 28 mm criteria column and two or three equal columns filling
the line. With `[caption]` it is numbered as a table. It stays on one page.

The third column exists if the opening has `[C]`; then every `\compare` needs
its `[c]`, written straight after the closing brace.

```latex
\begin{comparison}[Legile școlare]{Criteriu}{1864}{1896}
  \compare{Obligativitate}{8--12 ani}{7--14 ani}
  \compare{Gratuitate}{da}{da}
\end{comparison}

\begin{comparison}{Criteriu}{Atena}{Sparta}[Roma]
  \compare{Regim}{democrație}{oligarhie}[republică]
\end{comparison}
```

---

## Citations

Detail and examples per convention: [Citations](Citations).

| Command | Meaning |
|---|---|
| `\addbibresource{file.bib}` | preamble; declares a bibliography file, extension required |
| `\cite[pre][post]{key}` | **the** citation command. Write it before the punctuation |
| `\cite[post]{key}` | one optional argument is the post-note, usually the page |
| `\cites[pre][post]{k1}[post]{k2}` | several sources in one citation (note-based styles) |
| `\autocites[post]{k1}[post]{k2}` | the same for `authordate` and `numeric`; type a space before it, as `\autocites` does not add one |
| `\textcite[post]{key}` | names the author as part of the sentence |
| `\shortref[pre][post]{key}` | "Schnapp 1996, p. 13": family and year, never a note. For tables, timelines, attributions |
| `\printsources` | prints the bibliography, split in primary and secondary sources when some entries have `keywords={primary}` |
| `\printbibliography` | the plain biblatex command, for a custom list |

```latex
Școala era gratuită\cite[31]{lege1864}, afirmă sursa.
Vezi și\cites[Cf.][35]{iorga1928}[12]{schnapp1996}.
\textcite[45]{iorga1928} susține contrariul.
Tabel: \shortref[13]{schnapp1996}.
```

---

## Glossary and abbreviations

The entries live in a `.bib`-like file. Only those you use are printed.

```bibtex
@entry{sursa,
  name = {sursă primară},
  plural = {surse primare},
  description = {document produs în perioada studiată}
}
@abbreviation{onu,
  short = {ONU},
  long = {Organizația Națiunilor Unite}
}
```

| Command | Meaning |
|---|---|
| `\addterms{file.bib}` | preamble; loads terms and abbreviations; extension may be given |
| `\addterms[all]{file.bib}` | prints every entry, used or not |
| `\term{key}` | the term, singular |
| `\Term{key}` | capitalised, for the start of a sentence |
| `\terms{key}` | plural |
| `\abbr{key}` | an abbreviation: first use "long (SHORT)", then "SHORT" |
| `\Abbr{key}` | the same, capitalised |
| `\printterms` | the glossary, with its heading |
| `\printterms*` | the list only, under a heading of your own |
| `\printabbreviations` | the list of abbreviations |

```latex
O \term{sursa} este esențială; \terms{sursa} se compară.
\Abbr{onu} a fost fondată în 1945. \abbr{onu} are sediul la New York.

\printterms
\printabbreviations
```

Always give `plural=` for Romanian and French words, because the default just
appends an "s". Optional field `sort=` overrides the sort key. Sorting follows
the main language; in Romanian: a < ă < â, i < î, s < ș, t < ț.

Needs bib2gls and Java. If the document has no used entries, the printing
commands print nothing, not even a heading. More in
[Glossary and index](Glossary-and-index).

---

## Index

| Command | Result |
|---|---|
| `\index{Iorga, Nicolae}` | entry |
| `\index{stratigrafie!metodă}` | sub-entry |
| `\index{Ștefan@Ștefan cel Mare}` | sorted by the part before `@` |
| `\index{Dacia\|see{Romania}}` | cross-reference |
| `\index{Roma\|textbf}` | page number in bold |
| `\index{război\|(}` … `\index{război\|)}` | a page range |
| `\printindex` | two columns, added to the contents |

Write `\index` immediately after the word, with no space before it. More in
[Glossary and index](Glossary-and-index).

---

## Contents lists

`\tableofcontents`, `\listoffigures` and `\listoftables` are the standard
commands, restyled: accent numbers, muted page numbers, no leader dots. The
table of contents goes down to subsections. In books place them after
`\frontmatter` and `\maketitle`.

---

## Worksheets

Only in `texign-worksheet`. Every box environment, table, image, timeline and
citation works there as well.

### `exercise` environment

```tex
\begin{exercise}[title=…, points=…] … \end{exercise}
```

| Key | Meaning |
|---|---|
| `title` | shown after "Exercițiul n" |
| `points` | shown at the right; overrides the sum of its questions |

Numbered automatically; `\label` inside gives the number. If `points` is
absent, the exercise contributes the sum of its `\question[n]` to the worksheet
total, without showing it at the right. Use braces around a title containing a
comma: `title={Da, nu}`.

### `activity` environment

```tex
\begin{activity}[title] … \end{activity}
```

A green, unnumbered box worth no points, for group work or discussion.

### `questions` environment and `\question[points]`

Lettered a), b)…; the points appear in brackets before the text. Half points
are allowed.

### `choices` environment, `\choice`, `\correct`

Multiple choice, lettered A., B.… Mark the right answer with `\correct` instead
of `\choice`. With `answers=hide` nothing betrays it.

### Answer spaces

| Command | Default | Prints |
|---|---|---|
| `\answerlines[n]` | 3 | `n` writing lines |
| `\answerbox[height]` | 30mm | an empty frame |
| `\answergrid[height]` | 40mm | a 5 mm grid |
| `\blank[width]{answer}` | 30mm | a rule within the sentence; the answer when `answers=show` |

The first three vanish with `answers=show`.

### `answer` environment

A model answer, handled according to `answers=`. Place it inside an exercise so
that `answers=end` can group it under the right number. For an answer to appear
on the final page for a `\blank`, add an `answer` environment too.

### `\points{n}`

The correct word form for a number: "1 punct", "2 puncte", "20 de puncte",
"1,5 puncte"; in English "1 point"; in French "1 point", "2 points".

```latex
\begin{instructions}
Timp de lucru: 30 de minute. Se acordă \points{10} din oficiu.
\end{instructions}

\begin{exercise}[title=Date și evenimente]
  \begin{questions}
    \question[2] Când a avut loc Unirea?
    \answerlines[2]
    \begin{answer}În 1859.\end{answer}
    \question[1.5] Capitala era \blank[25mm]{București}.
  \end{questions}
\end{exercise}

\begin{exercise}[title=Grilă, points=3]
  \begin{choices}
    \choice Cuza a abdicat în 1859.
    \correct Cuza a abdicat în 1866.
  \end{choices}
\end{exercise}

\begin{activity}[Discuție]
Comparați cele două surse în perechi.
\end{activity}
```

---

## Layout helpers

| Command | Meaning |
|---|---|
| `\texignwide{content}` | content across text and margin, on the outer side. One unbreakable block; two passes. Same as text width without a margin column |
| `\texignfullwidth` | that width, as a length |
| `\texignmarginbarrier` | makes the margin stack of this page start below this point; for your own title blocks or openings |
| `\condensed` | condensed sans (see [Tables](#tables)) |

```latex
\texignwide{\centering\small Text pe toată lățimea.}
```

---

## Colours

Usable with `\color`, `\textcolor`, `\colorbox` and tints like `accent!20`.

| Name | Hex | Used for |
|---|---|---|
| `ink` | `#1F2328` | body text |
| `muted` | `#6A737D` | secondary text |
| `rule` | `#D0D4D9` | rules, answer spaces |
| `paper` | `#FFFFFF` | background |
| `accent` | `#963A45` | Bordo: numbers, labels, key rules |
| `example` | `#4F7149` | example boxes |
| `remark` | `#647080` | remarks, instructions |
| `warning` | `#B0781F` | warnings |
| `source` | `#74624F` | primary-source boxes |

```latex
\textcolor{accent}{un cuvânt} și \colorbox{accent!12}{o evidențiere}.
```

---

## The `texign` command

| Command | Effect |
|---|---|
| `texign new TYPE NAME` | creates `NAME.tex` in the current folder from the `article`, `book` or `worksheet` template; refuses to overwrite |
| `texign build FILE.tex` | full [build sequence](Build-sequence) |
| `texign watch FILE.tex` | builds, then rebuilds on every save in the folder; stop with Ctrl-C. Needs `inotify-tools` |
| `texign clean FILE.tex` | deletes `.texign/` beside the file and keeps the PDF |
| `texign doctor` | checks LuaLaTeX, latexmk, Biber, fonts, hyphenation, and runs a test build |
| `texign version` | prints the version |
| `texign update` | same as `texign-ctl update` |
| `texign install` | development only: links TeX and the command to this clone |
| `texign help` | the list above |

## The `texign-ctl` command

| Command | Effect |
|---|---|
| `scripts/texign-ctl install` | first install from a clone. Options on the [Installing](Installing) page |
| `texign-ctl update [--ref REF]` | installs the newest release or a given tag, branch or commit, after a test build |
| `texign-update` | short form of update; `--revert` goes back |
| `texign-ctl revert` | returns to the previous release; again to come back |
| `texign-ctl status` | version, paths, toolchain and font check |
| `texign-ctl version` | installed version |
| `texign-ctl remove [--yes]` | removes the install, never your documents |
