# Design

The identity is shared by every class. Authoritative values are in
[`DECISIONS.md`](https://github.com/istorie-petru/texign/blob/main/DECISIONS.md);
this page is a summary.

## Type

| Role | Font |
|---|---|
| Body | IBM Plex Serif, 10.5 pt, scaled 0.94 |
| Headings, labels, notes, captions | IBM Plex Sans |
| Code | IBM Plex Mono |
| Maths | IBM Plex Math |
| Narrow table columns | IBM Plex Sans Condensed |

Bold means SemiBold in every family. Fonts come from TeX Live, by file name.
Plex has no small caps, so acronyms are tracked capitals.

## Page (A4)

| | `notes=foot`, `end` | `notes=margin` |
|---|---|---|
| Top / bottom | 24 / 28 mm | 24 / 28 mm |
| Text width | 150 mm | 118 mm |
| Margin column | none | 42 mm, 8 mm gap |
| Inner margin | 30 mm (two-sided 26) | 22 mm |

## Paragraphs and headings

Block paragraphs, no indent, half a line between them.

| Heading | Space before | Space after | Style |
|---|---|---|---|
| `\section` | 34 pt | 12 pt | sans semibold, large, number in accent |
| `\subsection` | 24 pt | 8 pt | sans semibold, number muted |
| `\subsubsection` | 18 pt | 6 pt | sans medium, number muted |

A heading keeps at least a few lines of text with it: 9 lines for a section, 6
for a subsection, 5 for a subsubsection. The first and last two lines of a
paragraph stay together.

Line breaking prefers looser lines and hyphens to running into the margin
(`\tolerance=2000`, `\emergencystretch=4em`); long URLs break anywhere.

## Colour

[Named colours](Command-reference#colours). One accent, Bordo `#963A45`,
reserved for numbers, labels, and key rules. Each box type has a colour with a
meaning, and text remains ink.

## Components

- Boxes: a 2.2 pt coloured bar on the left, a 6 % tint, no frame.
- Tables: only horizontal rules (T1); tinted rows and accent headers when
  structured (T2).
- Captions go under images.
- URLs: text face, muted, no `https://`; the link still has the full address.
- Timeline: accent dates, dots and connecting line.
