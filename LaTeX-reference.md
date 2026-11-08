# LaTeX reference

Standard LaTeX that is useful in a Texign document, from everyday commands to
obscure but handy ones. For commands Texign adds, see the
[Command reference](Command-reference).

Unless a row says "needs `\usepackage{…}`", the command works in every Texign
class without loading anything. Texign compiles with LuaLaTeX, so type Unicode
directly: ă â î ș ț „ ” — € are all ordinary characters.

**Contents:**
[Text styles](#text-styles) ·
[Sizes](#sizes) ·
[Headings](#headings) ·
[Paragraphs and alignment](#paragraphs-and-alignment) ·
[Special characters](#special-characters) ·
[Quotation marks](#quotation-marks) ·
[Lists](#lists) ·
[Horizontal space](#horizontal-space) ·
[Vertical space](#vertical-space) ·
[Line and page breaks](#line-and-page-breaks) ·
[Cross-references and links](#cross-references-and-links) ·
[Notes](#notes) ·
[Figures and floats](#figures-and-floats) ·
[Tables](#tables) ·
[Boxes](#boxes) ·
[Colour](#colour) ·
[Maths](#maths) ·
[Code and verbatim](#code-and-verbatim) ·
[Columns](#columns) ·
[Multi-file documents](#multi-file-documents) ·
[Page furniture](#page-furniture) ·
[Lengths](#lengths) ·
[Counters](#counters) ·
[Your own commands](#your-own-commands) ·
[Fonts](#fonts) ·
[Debugging](#debugging) ·
[Obscure but useful](#obscure-but-useful)

---

## Text styles

| Command | Declaration | Result |
|---|---|---|
| `\textbf{…}` | `\bfseries` | bold |
| `\textit{…}` | `\itshape` | italic |
| `\emph{…}` | | emphasis; italic, and upright when nested in italic. Prefer it to `\textit` for meaning |
| `\textrm{…}` | `\rmfamily` | serif |
| `\textsf{…}` | `\sffamily` | sans |
| `\texttt{…}` | `\ttfamily` | monospace |
| `\textmd{…}` | `\mdseries` | medium weight (undoes bold) |
| `\textup{…}` | `\upshape` | upright (undoes italic) |
| `\textnormal{…}` | `\normalfont` | back to the default body style |
| `\underline{…}` | | underline that does not break across lines |
| `\textsuperscript{…}` | | superscript: sec. XIX\textsuperscript{e} |
| `\textsubscript{…}` | | subscript |
| `\MakeUppercase{…}` | | capitals |
| `\MakeLowercase{…}` | | lower case |

A command `\textbf{…}` applies to its argument. A declaration applies until the
end of the group: `{\bfseries several words}`.

**In Texign:** avoid `\textsc` and `\scshape`, because IBM Plex has no small
caps; use [`\acronym`](Command-reference#acronymtext). `\textsl` falls back to
italic for the same reason.

Better underlining and strike-through, breaking across lines (needs
`\usepackage{luacolor}` and then `\usepackage{lua-ul}`):

| Command | Result |
|---|---|
| `\underLine{…}` | underline |
| `\strikeThrough{…}` | strike-through |
| `\highLight[yellow]{…}` | highlighter |

---

## Sizes

From smallest to largest: `\tiny`, `\scriptsize`, `\footnotesize`, `\small`,
`\normalsize`, `\large`, `\Large`, `\LARGE`, `\huge`, `\Huge`.

They are declarations, so use a group and end with a paragraph if the text is
more than one line, or the line spacing will not follow:

```latex
{\small Text mai mic, pe mai multe rânduri.\par}
```

An exact size: `\fontsize{14}{18}\selectfont` (size and line distance).

---

## Headings

| Command | Level | In |
|---|---|---|
| `\part{…}` | −1 or 0 | book, article |
| `\chapter{…}` | 0 | book only |
| `\section{…}` | 1 | all |
| `\subsection{…}` | 2 | all |
| `\subsubsection{…}` | 3 | all |
| `\paragraph{…}` | 4 | all: a run-in heading |
| `\subparagraph{…}` | 5 | all |

Variations:

| Form | Effect |
|---|---|
| `\section*{…}` | no number, not in the contents |
| `\section[Short]{A very long title}` | the short text goes to the contents and header |
| `\addsec{…}` | KOMA: no number, **but in** the contents |
| `\addchap{…}` | KOMA, book: the same for a chapter, e.g. a preface |
| `\addpart{…}` | KOMA: the same for a part |
| `\minisec{…}` | KOMA: small unnumbered heading with no level or contents entry |

Book structure: `\frontmatter` (roman page numbers, unnumbered chapters),
`\mainmatter` (arabic, numbered), `\appendix` (chapters become "Anexa A"),
`\backmatter` (unnumbered chapters).

```latex
\addsec{Introducere}
\section{Primul capitol de text}
\minisec{O observație}
```

How deep numbering and the contents go:

```tex
\setcounter{secnumdepth}{2}   % number down to subsections
\setcounter{tocdepth}{1}      % contents down to sections
```

---

## Paragraphs and alignment

A blank line (or `\par`) ends a paragraph. In Texign paragraphs are separated
by half a line and not indented.

| Command | Effect |
|---|---|
| `\centering` | declaration: centred, usually inside a group or float |
| `\raggedright` | left-aligned |
| `\raggedleft` | right-aligned |
| `center`, `flushleft`, `flushright` environments | the same, with space above and below |
| `\noindent` | no indent for this paragraph |
| `\indent` | adds an indent |

---

## Special characters

These have a meaning to LaTeX and must be escaped to print:

| To print | Write |
|---|---|
| `%` | `\%` |
| `&` | `\&` |
| `$` | `\$` |
| `#` | `\#` |
| `_` | `\_` |
| `{` `}` | `\{` `\}` |
| `~` | `\textasciitilde` |
| `^` | `\textasciicircum` |
| backslash | `\textbackslash` |

Punctuation and symbols:

| Write | Gives | Use |
|---|---|---|
| `-` | hyphen | compound words |
| `--` | en dash | ranges: 1848--1849 |
| `---` | em dash | |
| `~` | non-breaking space | `p.~12`, `Fig.~\ref{x}` |
| `\dots` | ellipsis | |
| `\S`, `\P` | section and paragraph signs | |
| `\dag`, `\ddag` | daggers | |
| `\copyright`, `\textregistered`, `\texttrademark` | ©, ®, ™ | |
| `\textdegree` | ° | |
| `\textbullet`, `\textperiodcentered` | • and · | |
| `\textbar`, `\textless`, `\textgreater` | \| < > outside maths | |
| `\textquotesingle` | straight apostrophe | |
| `\textellipsis` | the ellipsis in text only | |

Since Unicode works, you can type `§`, `°`, `—` directly.

Accents typed the old way still work: `\'e`, `` \`a ``, `\^o`, `\"u`, `\c{c}`,
`\v{s}`, `\u{a}`, `\=a`, `\~n`, `\k{a}`, `\H{o}`, `\.z`, `\r{u}`.

---

## Quotation marks

Do not type straight `"` for quotes. Use `\enquote`, which picks the marks of
the current language, including nesting:

| Command | Purpose |
|---|---|
| `\enquote{…}` | quotation marks: „…” in Romanian, “…” in English, « … » in French |
| `\foreignquote{french}{…}` | quotes **and** hyphenation of that language |
| `\hyphenquote{french}{…}` | hyphenation of that language, marks of the current one |
| `\textquote{…}` | inline quotation |
| `\blockquote{…}` | display when long, inline when short |

```latex
El a spus: \enquote{Am citit \enquote{Cronica} ieri}.
```

---

## Lists

`itemize` (bullets), `enumerate` (numbers), `description` (labels).

```latex
\begin{itemize}
  \item Primul
  \item[--] Cu semn propriu
\end{itemize}

\begin{enumerate}[label=\alph*), start=3]
  \item Punctul c
\end{enumerate}

\begin{description}
  \item[Termen] Explicația lui
\end{description}
```

Options for lists (enumitem is loaded), in square brackets after `\begin{…}`:

| Key | Effect |
|---|---|
| `label=\arabic*.` | format; also `\alph*`, `\Alph*`, `\roman*`, `\Roman*` |
| `start=5` | start number |
| `resume` | continue the numbering of the previous list |
| `noitemsep` | no space between items |
| `nosep` | no vertical space at all |
| `leftmargin=2em` | indent |
| `itemsep=6pt`, `topsep=4pt` | spacing |

---

## Horizontal space

From narrow to wide:

| Command | Width |
|---|---|
| `\!` | negative thin space (maths) |
| `\,` or `\thinspace` | thin: `5\,km` |
| `\:` | medium |
| `\;` | thick |
| `\enspace` | ½ em |
| `\ ` (backslash-space) | one normal space |
| `\quad` | 1 em |
| `\qquad` | 2 em |
| `\hspace{1cm}` | exact; `\hspace*{…}` also at line start |
| `\hfill` | fills all available space |
| `\dotfill` | fills with dots |
| `\hrulefill` | fills with a rule |

```latex
Stânga\hfill Dreapta

Capitol\dotfill 12
```

`\phantom{text}` reserves the room of `text` without printing it;
`\hphantom` only its width, `\vphantom` only its height.

---

## Vertical space

| Command | Effect |
|---|---|
| `\smallskip`, `\medskip`, `\bigskip` | ¼, ½, 1 line, between paragraphs |
| `\vspace{1cm}` | exact |
| `\vspace*{1cm}` | also at the top of a page |
| `\vfill` | fills the rest of the page |
| `\null` | an empty box to anchor space on an empty page |

```latex
Titlu

\vfill

Text jos pe pagină.
```

---

## Line and page breaks

| Command | Effect |
|---|---|
| `\\` | new line, no justification. `\\[2mm]` adds space; `\\*` forbids a page break after |
| `\newline` | new line in text |
| `\linebreak[n]` | requests a break, justifying the line; 0 to 4 for how strongly |
| `\nolinebreak[n]` | discourages one |
| `\pagebreak[n]` | requests a page break, keeping the page full |
| `\nopagebreak[n]` | discourages one |
| `\newpage` | ends the page now |
| `\clearpage` | ends the page and prints waiting floats |
| `\cleardoublepage` | the same, continuing on an odd page |
| `\enlargethispage{2\baselineskip}` | gives the page a bit more room |
| `\needspace{5\baselineskip}` | new page unless that much room is left |
| `\-` | permitted hyphenation point: `mo\-no\-pol` |
| `\hyphenation{Bră-tia-nu}` | hyphenation rule for the document, in the preamble |
| `\babelhyphenation[romanian]{Bră-tia-nu}` | the same, for one language only |
| `\allowbreak` | allows a line break with no hyphen, e.g. after a slash |
| `\nobreak` | forbids a break at this point |
| `\mbox{word}` | keeps a word whole on the line |
| `sloppypar` environment, `\sloppy`, `\fussy` | looser or stricter line breaking |

---

## Cross-references and links

| Command | Result |
|---|---|
| `\label{key}` | marks the place; put it after `\section`, `\caption` or `\item` |
| `\ref{key}` | its number |
| `\pageref{key}` | its page |
| `\nameref{key}` | its title |
| `\autoref{key}` | "section 3": with a word from hyperref |
| `\hyperref[key]{text}` | any text as an internal link |
| `\href{https://…}{text}` | external link |
| `\url{…}` | a printed address that can break anywhere |
| `\nolinkurl{…}` | the same without a link |
| `\hypertarget{name}{text}`, `\hyperlink{name}{text}` | manual anchor and link |
| `\phantomsection` | anchor before a manual `\addcontentsline` |

```latex
\section{Metodă}\label{sec:metoda}
Vezi secțiunea~\ref{sec:metoda}, p.~\pageref{sec:metoda}.
\href{https://example.org}{Un site}.
```

Prefix keys by type (`fig:`, `tab:`, `sec:`, `cap:`). PDF properties:
`\hypersetup{pdftitle={…}, pdfauthor={…}}`.

---

## Notes

**In Texign, use [`\note`](Command-reference#notes).** Lower-level forms:

| Command | Purpose |
|---|---|
| `\footnote{…}` | ordinary footnote, whatever the note mode |
| `\footnotemark` + `\footnotetext{…}` | mark and text separately, for places where `\footnote` fails, such as tables and headings |

Avoid `\marginpar`: Texign manages the margin column itself and the two would
overlap.

---

## Figures and floats

[`\image`](Command-reference#images) covers the usual case. For finer control:

```latex
\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.5\linewidth]{exemplu}
  \caption[Scurt]{Legendă lungă a figurii}\label{fig:ex}
\end{figure}
```

Placement letters: `h` here, `t` top, `b` bottom, `p` own page; `!` relaxes the
restrictions; `[H]` is exactly here, and needs `\usepackage{float}`.

`\includegraphics` keys:

| Key | Effect |
|---|---|
| `width=`, `height=` | size; `0.5\linewidth`, `4cm` |
| `keepaspectratio` | do not distort when both are given |
| `scale=0.5` | scale factor |
| `angle=90` | rotation |
| `page=3` | that page of a PDF |
| `trim=1cm 0 1cm 2cm, clip` | cut left, bottom, right, top |

| Command | Purpose |
|---|---|
| `\caption[short]{long}` | caption; short version for the list of figures |
| `\captionof{figure}{…}` | a caption outside a float, e.g. in a minipage |
| `\clearpage` | forces waiting floats to print |
| `\FloatBarrier` | floats may not pass this point; needs `\usepackage{placeins}` |
| `\includepdf[pages=-]{file}` | inserts PDF pages; needs `\usepackage{pdfpages}` |

Text wrapping around a figure needs `\usepackage{wrapfig}`.

---

## Tables

Column types: `l`, `c`, `r`, `p{3cm}` (a wrapped paragraph), `m{3cm}` and
`b{3cm}` (the same, vertically centred or bottom-aligned), `@{}` (removes the
side padding), `>{\centering\arraybackslash}p{3cm}` (a centred wrapped column).

| Command | Purpose |
|---|---|
| `&`, `\\` | next cell, next row |
| `\multicolumn{2}{c}{…}` | a cell across columns |
| `\cmidrule(lr){2-3}` | a partial rule, trimmed left and right |
| `\addlinespace` | extra space between groups of rows |
| `\arraystretch` | `\renewcommand{\arraystretch}{1.3}`: row height |
| `\tabcolsep` | half of the gap between columns |
| `\rowcolor{accent!10}` | row background |
| `\cellcolor{accent!10}` | cell background |
| `\multirow{2}{*}{…}` | a cell across rows; needs `\usepackage{multirow}` |
| `tabularx` environment | stretches `X` columns to a given width; needs `\usepackage{tabularx}` |

```latex
\begin{tabular}{@{}llr@{}}
  \toprule
  \multicolumn{2}{c}{Nume} & Vârstă \\
  \cmidrule(lr){1-2}
  Ion & Pop & 40 \\
  \bottomrule
\end{tabular}
```

**Tables longer than a page** use `longtable` (loaded):

```latex
\begin{longtable}{lr}
  \caption{Tabel lung}\\
  \toprule
  \head{Oraș} & \head{An} \\
  \midrule
  \endfirsthead
  \toprule
  \head{Oraș} & \head{An} \\
  \midrule
  \endhead
  \bottomrule
  \endlastfoot
  Iași & 1408 \\
\end{longtable}
```

Note the `\\` after the caption and that `longtable` is not placed in a `table`
environment.

---

## Boxes

| Command | Purpose |
|---|---|
| `\mbox{…}` | one unbreakable line |
| `\makebox[4cm][c]{…}` | a box of a set width; alignment `l`, `c`, `r`, `s` |
| `\fbox{…}` | framed box |
| `\framebox[4cm][c]{…}` | framed with a set width |
| `\parbox[t]{5cm}{…}` | a paragraph in a box; `t`, `c`, `b` align it to the line |
| `minipage` environment | the same, allows lists, footnotes and everything else |
| `\raisebox{2pt}{…}` | moves up or down |
| `\rule{3cm}{0.4pt}` | a solid rectangle; `\rule{0pt}{3ex}` is an invisible prop |
| `\strut` | an invisible prop of one line's height |
| `\scalebox{1.5}{…}` | scaled |
| `\rotatebox{90}{…}` | rotated |
| `\reflectbox{…}` | mirrored |
| `\resizebox{4cm}{!}{…}` | to a set width; `!` keeps proportions |

```latex
\begin{minipage}[t]{0.48\linewidth} Stânga \end{minipage}\hfill
\begin{minipage}[t]{0.48\linewidth} Dreapta \end{minipage}
```

---

## Colour

| Command | Result |
|---|---|
| `\textcolor{name}{…}` | coloured text |
| `\color{name}` | declaration |
| `\colorbox{name}{…}` | background |
| `\fcolorbox{frame}{bg}{…}` | frame and background |
| `\definecolor{mine}{HTML}{336699}` | a new colour; models also `rgb`, `gray`, `cmyk` |

Mix with `accent!30` (30 % accent, on white) or `accent!30!black`. Texign's
colour names are in the [Command reference](Command-reference#colours).

---

## Maths

Inline `$a^2$`, displayed `\[ a^2 \]`, numbered `equation`; several aligned
lines with `align` and `&`. amsmath is loaded.

| Purpose | Write |
|---|---|
| Sub- and superscript | `x_i`, `x^{2n}` |
| Fractions, roots | `\frac{a}{b}`, `\sqrt{x}`, `\sqrt[3]{x}` |
| Sum, product, integral | `\sum_{i=1}^{n}`, `\prod`, `\int_0^1` |
| Relations | `\leq`, `\geq`, `\neq`, `\approx`, `\equiv`, `\in`, `\subset` |
| Operators | `\times`, `\cdot`, `\pm`, `\div` |
| Arrows | `\to`, `\Rightarrow`, `\Leftrightarrow` |
| Other | `\infty`, `\partial`, `\ldots`, `\cdots` |
| Greek | `\alpha`, `\beta`, `\pi`, `\Omega` |
| Text within | `\text{dacă } x > 0` |
| Bold and upright | `\symbf{x}`, `\mathrm{d}x` |
| Auto-size brackets | `\left( \frac{a}{b} \right)` |
| Over and under | `\overline{x}`, `\hat{x}`, `\vec{v}` |
| Cases, matrices | `cases`, `pmatrix`, `bmatrix` environments |
| A new operator | `\DeclareMathOperator{\sgn}{sgn}`, in the preamble |
| Maths anywhere | `\ensuremath{…}`, in your own commands |

```latex
\begin{align}
  a &= b + c \\
  d &= \frac{a}{2}
\end{align}
```

---

## Code and verbatim

| Command | Purpose |
|---|---|
| `\verb\|text\|` | inline, exactly as typed; any delimiter; not in arguments of other commands |
| `verbatim` environment | a block, exactly as typed |
| `\texttt{…}` | monospace, with commands still active |
| `comment` environment | ignores a block |
| `lstlisting` environment | code with highlighting; needs `\usepackage{listings}` |

---

## Columns

```latex
\begin{multicols}{2}
Text pe două coloane, cu trecere automată.
\columnbreak
A doua coloană.
\end{multicols}
```

`multicols*` does not balance the last page's columns.

---

## Multi-file documents

| Command | Purpose |
|---|---|
| `\input{file}` | inserts the file, as if typed there |
| `\include{file}` | for chapters: starts a new page and has its own aux file |
| `\includeonly{a,b}` | preamble: compile only these, keeping page numbers |
| `\IfFileExists{f}{yes}{no}` | conditional on a file |

---

## Page furniture

| Command | Purpose |
|---|---|
| `\thepage` | current page number |
| `\pagenumbering{roman}` | style: `arabic`, `roman`, `Roman`, `alph`, `Alph` |
| `\pagestyle{empty}` | `empty`, `plain.scrheadings`, `scrheadings` |
| `\thispagestyle{empty}` | for one page |
| `\markboth{left}{right}`, `\markright{…}` | set running heads by hand |
| `\today` | today's date in the document language |
| `\addcontentsline{toc}{section}{Text}` | manual contents entry |
| `\addtocontents{toc}{\protect\newpage}` | any command, into the contents |
| `\pageref{LastPage}` | total pages; needs `\usepackage{lastpage}` |

KOMA extras: `\ihead`, `\chead`, `\ohead`, `\ifoot`, `\cfoot`, `\ofoot` set header
and footer slots; `\setkomafont{section}{…}` and `\addtokomafont` change element
fonts. Changing them departs from the identity, so do it only for a deliberate
one-off.

---

## Lengths

Units: `pt`, `mm`, `cm`, `in`, `em` (width of an M), `ex` (height of an x),
`sp`, `bp`.

| Length | Meaning |
|---|---|
| `\textwidth`, `\textheight` | the text block |
| `\linewidth` | current line, inside lists and minipages too. Use it for sizing |
| `\columnwidth` | the current column |
| `\paperwidth`, `\paperheight` | the page |
| `\marginparwidth`, `\marginparsep` | the margin column and its gap |
| `\baselineskip` | distance between lines |
| `\parskip`, `\parindent` | paragraph separation and indent |

| Command | Purpose |
|---|---|
| `\setlength{\parskip}{1em}` | sets a length |
| `\addtolength{\parskip}{2pt}` | adds to it |
| `\newlength{\mine}` | creates one |
| `\settowidth{\mine}{text}` | measures text; also `\settoheight`, `\settodepth` |
| `\the\textwidth` | prints a length |
| `\stretch{2}` | in `\hspace` or `\vspace`: a proportional fill |
| `\dimexpr 1cm+2pt\relax` | arithmetic with lengths |

---

## Counters

| Command | Purpose |
|---|---|
| `\newcounter{c}` | creates it |
| `\setcounter{c}{5}`, `\addtocounter{c}{1}` | sets, adds |
| `\stepcounter{c}` | adds one |
| `\refstepcounter{c}` | adds one, and it can be `\label`led |
| `\value{c}` | numeric value, for calculations |
| `\thec` | prints it |
| `\arabic{c}`, `\roman{c}`, `\Roman{c}`, `\alph{c}`, `\Alph{c}`, `\fnsymbol{c}` | prints in a given style |

Common counters: `page`, `section`, `chapter`, `figure`, `table`, `footnote`,
`enumi`, `secnumdepth`, `tocdepth`.

---

## Your own commands

Modern (recommended) forms:

```tex
\NewDocumentCommand{\oras}{O{România} m}{\textbf{#2} (#1)}
\NewDocumentEnvironment{caseta}{m}{\textbf{#1}: }{\par}
```

`m` is a required argument; `o` optional; `O{x}` optional with a default; `s` a
star; `+m` an argument that may contain blank lines.

Classic forms:

| Command | Purpose |
|---|---|
| `\newcommand{\x}[1]{…#1…}` | new; `[2][default]` makes the first optional |
| `\renewcommand{\x}{…}` | replaces |
| `\providecommand{\x}{…}` | only if not already defined |
| `\newenvironment{e}{before}{after}` | environment |
| `\let\old\new` | a copy of a command's current meaning |
| `\def\x{…}` | the TeX primitive, without checks |

```latex
\newcommand{\secol}[1]{sec.~\MakeUppercase{#1}}
\newcommand{\autor}{N.~Iorga}
\autor{} a scris mult.
```

Note the `{}` after a command with no arguments: LaTeX otherwise swallows the
space. Definitions go in the preamble, or a file you `\input`.

---

## Fonts

| Command | Purpose |
|---|---|
| `\addfontfeatures{Numbers=OldStyle}` | changes a feature of the current font |
| `\addfontfeatures{LetterSpace=5}` | letter-spacing |
| `\newfontfamily\mine{IBMPlexSerif}[Extension=.otf, UprightFont=*-Light]` | a new family from a font file |
| `\linespread{1.2}\selectfont` | line spacing |
| `\textls[50]{text}` | letter-spacing via microtype |
| `\microtypesetup{activate=false}` | turns microtype off, to diagnose |

Texign's fonts are deliberate. Use another family only for a specific purpose,
such as a Greek or Cyrillic passage Plex does not cover.

---

## Debugging

| Command | Purpose |
|---|---|
| `\typeout{text}` | writes to the terminal and log |
| `\listfiles` | preamble: lists loaded files with versions at the end of the log |
| `\show\cmd` | stops and shows a definition |
| `\meaning\cmd` | prints a definition into the document |
| `\showthe\textwidth` | shows a value in the log |
| `\overfullrule=5pt` | preamble: black bars mark every overfull line |
| `\tracingmacros=1` | traces expansions to the log, with `\tracingonline=1` to the terminal |
| `\errorcontextlines=100` | longer error contexts |
| `\batchmode`, `\nonstopmode` | how much LaTeX stops on errors |
| `\stop`, `\endinput` | stops reading the document or the file here |

Bisecting: put `\end{document}` in the middle of a broken file; if it compiles,
the error is below.

---

## Obscure but useful

| Command | Purpose |
|---|---|
| `\ignorespaces` | in your macros: ignores the spaces after |
| `\unskip` | removes the space just typed |
| `\relax` | does nothing; ends a number or stops a command looking ahead |
| `\leavevmode` | starts a paragraph without printing anything |
| `\protect` | shields a fragile command inside a moving argument |
| `\texorpdfstring{TeX}{plain}` | a heading with one version for the page and another for PDF bookmarks |
| `\pdfbookmark[1]{Text}{name}` | a PDF bookmark without a heading |
| `\discretionary{pre}{post}{none}` | a custom break: what is printed before, after, or with no break |
| `\inteval{2*3}` | prints an integer calculation |
| `\fpeval{round(2/3,2)}` | prints a decimal calculation |
| `\dimeval{1cm+2pt}` | prints a calculated length |
| `\IfBlankTF{#1}{empty}{not}` | tests an argument in your macros |
| `\ifthenelse{\value{c}>1}{a}{b}` | a readable conditional |
| `\AtBeginDocument{…}`, `\AtEndDocument{…}` | code to run at those moments |
| `\AddToHook{env/quotation/begin}{…}` | code at the start of any environment |
| `\selectlanguage{english}` | language switch to the end of the group; prefer `\inlang` |
| `\foreignlanguage{french}{…}` | babel's form of `\inlang`, with babel's names |
| `\directlua{tex.print(2^10)}` | runs Lua and prints the result |
| `\nocite{key}`, `\nocite{*}` | adds to the bibliography without citing |
| `\citeauthor{k}`, `\citetitle{k}`, `\citeyear{k}` | one part of a citation |
| `\fullcite{k}` | the full entry, in the text |
| `\footcite{k}` | always a footnote |
| `\parencite{k}` | in parentheses |
| `\settoheight`, `\settodepth` | measures text |
| `\ifdefined\x … \else … \fi` | tests whether a command exists |
| `\thanks{…}` | inside `\author`: an acknowledgement note |
| `\dictum[Author]{Text}` | KOMA: an epigraph, before the chapter text |
| `\captionabove{…}`, `\captionbelow{…}` | KOMA: fixes the caption position |
