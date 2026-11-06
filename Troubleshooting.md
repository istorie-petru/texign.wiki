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

**"Language 'nil' not supported" from biblatex.** Harmless; known.
