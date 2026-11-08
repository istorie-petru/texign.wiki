# Troubleshooting

Start with `texign-ctl status`: it shows the installed version and checks
every tool and font Texign needs.

**`File 'texign-article.cls' not found`.** TeX does not see the install.
`kpsewhich texign-article.cls` should print a path under `~/texmf`. If it
prints nothing, run `texign-ctl install` again (from a clone) or check that
`kpsewhich -var-value TEXMFHOME` is the folder the installer linked into.

**`texign: command not found`.** `~/.local/bin` is not on your `PATH`. Add
`export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` or `~/.zshrc` and open
a new terminal.

**A font is missing (`IBMPlex…otf`).** Install TeX Live's `plex` and
`plex-otf` packages (Arch: part of `texlive-fontsextra`). Texign never uses
system fonts.

**bib2gls fails.** It needs a Java runtime (`java -version`).

**An update failed its test build.** Nothing was changed; the version you
had is still current. The output shows the first error. Report it with
`texign-ctl status`.

**A new release changed my document.** `texign-update --revert` goes back to
the previous release at once.

**The build stops.** The first LaTeX error is shown with its file and line;
the full log is `.texign/<name>.log`. `texign clean FILE.tex` and building
again rules out stale auxiliary files.

## Common LaTeX errors

The first error is the real one; later ones are often consequences. Read the
`l.123` line number in the message.

| Message | Meaning | Fix |
|---|---|---|
| `Undefined control sequence` | a misspelt command or a missing package | check the last command on the line shown |
| `Missing $ inserted` | `_` or `^` in text, or a maths command outside maths | `\_` or `$…$` |
| `Paragraph ended before \note code was complete` | a blank line inside `\note`, or a missing `}` | remove the blank line, or check braces |
| `Runaway argument` | a missing `}` | look above the reported line |
| `Too many }'s` / `Extra }` | an unmatched closing brace | |
| `Missing } inserted` | an unmatched opening brace | |
| `\begin{x} ended by \end{y}` | environments closed in the wrong order | |
| `Misplaced alignment tab character &` | `&` in text | `\&` |
| `Extra alignment tab` | more cells than columns in a row | |
| `Illegal parameter number` | `#` in text | `\#` |
| `File 'x' not found` | wrong name or path | |
| `Unknown language` | a bad `lang=` or `\inlang` value | see [Languages](Languages) |
| `Environment exercise undefined` | worksheet commands in another class | use `texign-worksheet` |
| `Something's wrong--perhaps a missing \item` | a list without `\item`, or `\\` where it does not belong | |

## Warnings and visual problems

| Symptom | Cause | Fix |
|---|---|---|
| `??` in the text | a key that does not exist, or a build not finished | check the key; use `texign build` |
| `[key]` in bold in a citation | key absent from the `.bib` | check spelling, or `\addbibresource` |
| Empty bibliography | nothing cited or Biber failed | see `.texign/*.blg` |
| `Overfull \hbox` | a line too wide | see below |
| A grey box instead of an image | file not found | check name and folder |
| Timeline line or margin notes misplaced | positions from an older pass | `texign clean` then build |
| `Margin items from page N continue on the next page` | too many notes on a page | shorten notes, or `notes=foot` |
| `Font shape … undefined` with small caps | Plex has none | use `\acronym` |
| A missing ș or ț | a font without the glyph | do not change the fonts; see [Languages](Languages#romanian) |
| A heading moved to the next page, leaving space | it keeps some text with it, by design | accept it or `\enlargethispage` |
| An image far from its text | `body` and `wide` are floats | refer by `\ref`, or use `\clearpage` before the next section |
| Worksheet total is empty | first pass | use `texign build` |
| `Language 'nil' not supported` from biblatex | harmless, known | ignore |

**An overfull line.** Texign already prefers loose lines. If a word still sticks
out, add a hyphenation point (`Bră\-tia\-nu`), register it with
`\babelhyphenation`, or rephrase the sentence.

## Finding the cause

1. `texign clean FILE.tex`, build again.
2. Look at `.texign/FILE.log` around the first `!`.
3. Bisect: move `\end{document}` higher until the error goes.
4. For a package clash: remove the `\usepackage` lines you added, one at a time.
5. Report with `texign-ctl status` and a minimal file.
