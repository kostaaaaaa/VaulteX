# VaulteX

A vault of LaTeX templates that share one look. Compiled PDFs are in [`output/`](output/).

| Template | Folder | Built on |
| --- | --- | --- |
| Slides | `presentation/` | beamer, 16:9, `\usetheme{vaultex}` |
| Research note | `quick-note/` | article, `\usepackage{vaultex-notes}` |
| Poster | `poster/` | beamerposter, A0, `\usetheme{vaultexposter}` |
| Resume | `resume/` | standalone, does not use the shared style |

## Shared style

Everything lives in [`style/`](style/):

| File | Purpose |
| --- | --- |
| `vaultex.sty` | Palettes, fonts (XCharter, Fira Sans, newtxmath), `\vxrule`, `\eq` |
| `beamerthemevaultex.sty` | Slide theme |
| `beamerthemevaultexposter.sty` | Poster theme |
| `vaultex-notes.sty` | Note layout |

Each template folder has a `.latexmkrc` that adds `../style` to the TeX search path, so `latexmk` finds the shared files both locally and in CI. To use a template elsewhere (e.g. Overleaf), copy the files from `style/` next to the `.tex` file.

## Palettes

Pass a palette name as an option to the theme or package:

```latex
\usetheme[iris]{vaultex}              % slides
\usetheme[moss]{vaultexposter}        % poster
\usepackage[lagoon]{vaultex-notes}    % notes
```

| Name | Dark | Mid | Light |
| --- | --- | --- | --- |
| `lagoon` (default) | `#142F39` | `#3E8576` | `#D9E9AF` |
| `moss` | `#16423C` | `#6C8D55` | `#F4DE6E` |
| `iris` | `#1B1D4A` | `#6A5ACD` | `#D4D0F7` |
| `burgundy` | `#3B0D18` | `#912338` | `#F3DFC1` |

For a custom palette, call `\vaultexpalette{dark}{mid}{light}` with hex codes in the preamble.
Every palette defines the colours `vxdark`, `vxmid`, `vxlight`, plus derived `vxtint` (backgrounds), `vxaccent` (text accents), `vxtext` (body text) and `vxmuted` (secondary text). You can use them anywhere, e.g. in TikZ or pgfplots.

## Template features

**Slides.** A progress bar runs along the top. Each `\section` gets a divider slide automatically; add `\AtBeginSection{}` to turn that off. `\begin{frame}[standout]` gives a dark, centred closing slide. `\titlegraphic{...}` places a logo on the title slide.

**Poster.** `\logoleft{...}` and `\logoright{...}` put logos in the header. `\footercontent{left \hfill right}` adds a footer band. `\colwidth`, `\sepwidth` and `\separatorcolumn` lay out the three columns. `block`, `alertblock` and `exampleblock` each have their own style.

**Notes.** `\affiliation{...}`, `\shorttitle{...}` (for the running header) and `\notetype{...}` (the label above the title) extend the title block. `\begin{callout}[title=...]` makes a highlighted box. Citations use natbib with `apsrev4-2`.

## Building

```sh
cd presentation && latexmk -pdf presentation.tex
```

On every pull request CI compiles all templates. On pushes to `main` it opens a PR that updates `output/`.
