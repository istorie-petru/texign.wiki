# Workflows

## Writing loop

```bash
texign watch eseu.tex
```

Open the PDF in a viewer that reloads by itself (Okular, Evince, Zathura).
Fix errors from the top: the first one is the real one.

## Same article, different journal requirements

Change only the class line.

| Requirement | Options |
|---|---|
| Romanian journal | `[citations=academia, notes=foot]` |
| Chicago notes | `[citations=chicago, notes=foot, lang=en]` |
| Author-date | `[citations=chicago-authordate, lang=en]` |
| Reader edition | `[notes=margin]` |

## Book in several files

```
carte/
  carte.tex          class, settings, \input of the chapters
  surse.bib
  termeni.bib
  capitole/01-inceput.tex
  imagini/
```

`\input{capitole/01-inceput}` keeps the build simple. For a very long book use
`\include` with `\includeonly{capitole/05}` in the preamble while working on one
chapter: page numbers and references are retained.

To keep images in a folder, write `\image{imagini/harta}{…}` or add to the
preamble `\graphicspath{{imagini/}}`.

## One worksheet, two versions

Keep `fisa.tex` as is, and add a second file next to it:

```tex
% fisa-profesor.tex
\PassOptionsToClass{answers=show}{texign-worksheet}
\input{fisa}
```

`texign build fisa.tex` gives the student copy, and
`texign build fisa-profesor.tex` the teacher's, always in sync. For an answer
key at the back use `answers=end`.

## Handing in a source

```bash
texign clean eseu.tex
```

Then archive the folder. A reader needs Texign installed, or the PDF.

## Before printing

- Is the log free of warnings about missing images? `grep -i "missing\|not found" .texign/eseu.log`
- Any overfull lines? Add `\overfullrule=5pt` to the preamble once.
- Are there `??` in the text? Then a key is wrong: `grep -n "undefined" .texign/eseu.log`
- Page count for printing a book: a multiple of 4 suits most printers.

## Keeping Texign up to date

`texign-update` before starting a new project; `texign-update --revert` if a
release changes the look of a document you are finishing. A finished document
stays reproducible if you note `texign version` with it.
