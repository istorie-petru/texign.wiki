# Installing

Texign installs for **one user**, without `sudo`, and touches nothing outside
your home folder.

## Requirements

TeX Live 2024 or newer, with Romanian hyphenation (and French, for `lang=fr`), including LuaLaTeX, Biber, bib2gls (and a Java runtime),
upmendex, KOMA-Script and the IBM Plex fonts (`plex`, `plex-otf`), plus `git`.
`texign-ctl status` checks all of them and names what is missing:

| System | Command |
|---|---|
| Arch | `sudo pacman -S texlive texlive-langeuropean texlive-langfrench biber jre-openjdk-headless` |
| Debian / Ubuntu | `sudo apt install texlive-full default-jre-headless poppler-utils` |
| TeX Live from tug.org | `tlmgr install scheme-medium plex plex-otf biber biblatex glossaries-extra bib2gls upmendex koma-script` |

## Install

```bash
git clone https://github.com/istorie-petru/texign.git /tmp/texign
/tmp/texign/scripts/texign-ctl install
rm -rf /tmp/texign
```

| Option | Effect |
|---|---|
| *(none)* | the latest release tag |
| `--main` | follow the `main` branch: `texign-update` takes its newest commit |
| `--ref=v0.1.0` | one particular tag, branch or commit |
| `--dev` | link to the clone itself, for working on Texign (`git pull` updates it) |
| `--no-check` | skip the test build (not recommended) |

After installing, check with:

```bash
texign doctor
```

Optional: `inotify-tools` for `texign watch`.

## Where things go

```
~/.local/share/texign/releases/<version>-<commit>/   one folder per release
~/.local/share/texign/current  -> releases/…         what TeX uses now
~/.local/share/texign/previous -> releases/…         what 'revert' returns to
~/texmf/tex/latex/texign       -> current/tex/latex/texign
~/.local/bin/texign            -> current/tools/texign
~/.local/bin/texign-ctl, texign-update               copies, replaced on update
```

`~/texmf` is TeX Live's `TEXMFHOME`; if yours is elsewhere, the installer
uses it. If `~/.local/bin` is not on your `PATH`, the installer prints the
line to add to `~/.bashrc` or `~/.zshrc`.

## Updating and going back

`texign-update` fetches the newest release, builds a test document with it
and only then makes it current; if the build fails, nothing changes. The
three newest releases are kept. `texign-update --revert` swaps back to the
previous one, and running it again returns.

## Working on Texign itself

`scripts/texign-ctl install --dev` from a clone links TeX and the commands to
that clone, so changes apply at once and `git pull` updates it. `TEXIGN_HOME`
and `TEXIGN_BIN` move the data and command folders, as the install test does.

## Removing

`texign-ctl remove` asks for confirmation, then deletes
`~/.local/share/texign`, the link in `~/texmf` and the three commands. Your
documents are never touched, and a real (non-link) `texign` folder in
`~/texmf` is never replaced or deleted.
