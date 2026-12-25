<img src="assets/lockup.png" alt="docx2md" width="480">

[![release](https://img.shields.io/github/v/release/vallerydelexy/docx2md?color=15202B)](../../releases)
[![license](https://img.shields.io/github/license/vallerydelexy/docx2md?color=15202B)](LICENSE)

A small window over [pandoc](https://pandoc.org) and a built-in PDF reader:
Word, PDF and Markdown documents in either direction, with equations and
figures kept whole where the format allows it.

![The docx2md window](assets/screenshot.png)

## Why

Converting a worksheet, a report or a thesis chapter usually loses the parts
that took the longest to write: the equations and the diagrams. Between Word
and Markdown, docx2md keeps them: Word equations come out as `$LaTeX$`, images
come out as a `media/` folder the Markdown links to, and going back puts native
Word equations and embedded pictures in the `.docx` again.

PDF has no editable structure to preserve, so docx2md recovers one: headings,
lists, tables, links, emphasis, and figures become Markdown, and Markdown turns
back into a typeset PDF with its equations and images in place.

## What it does

**Word → Markdown**

- Layout-frame tables (the bordered boxes exam documents are built from) come
  out as plain paragraphs, so the question number stays a paragraph.
- Word's non-breaking space inside equations — `\text{~cm}` — becomes a real
  space: `$21\text{ cm}$`.
- Images go to `media/<document>-<name>.png` and the Markdown points there, so
  several documents can share one output folder without clobbering each other.
- Image width and height attributes are dropped: they are Word layout, not
  meaning.

**PDF → Markdown**

- Headings, paragraphs, lists, tables, links, emphasis and code are
  reconstructed by [go-fast-pdf](https://github.com/go-fast-docs/go-fast-pdf),
  with no external PDF tool needed.
- Figures are saved under `media/` with content-hash names and linked from the
  Markdown, so several PDFs can share one output folder safely.

**Markdown → Word**

- `$LaTeX$` becomes a native Word equation (`m:oMath`), `media/` images are
  embedded.
- Images resolve relative to the Markdown file, so the sibling `media/` folder
  needs no copying.

**Markdown → PDF**

- `$LaTeX$` is typeset as MathML, `media/` images are embedded, and the page is
  laid out in A4 with print CSS.
- `$LaTeX$` is typeset as MathML, `media/` images are embedded, and the page is
  laid out in A4 with print CSS.
- Uses a PDF engine pandoc already has (Typst, XeLaTeX/LuaLaTeX/LaTeX,
  WeasyPrint, wkhtmltopdf and friends), or, when none is installed, headless
  Edge/Chrome printing the HTML — Edge is already present on Windows.

## Known limits

- PDF equations are extracted as readable text glyphs, not reconstructed LaTeX.
- Scanned PDFs without a text layer are not OCRed.
- Markdown → PDF requires either an installed pandoc PDF engine or Edge/Chrome.

**Any direction, without switching modes** — pick, drop or name `.docx`, `.pdf`
or `.md` files and the window follows them. A folder on the command line
converts everything in it (Markdown files default to Markdown → Word; use the
window to choose Markdown → PDF):

```sh
docx2md.exe ..\documents          # -> ..\documents-md
docx2md.exe ..\documents-md       # -> ..\documents-md-docx
docx2md.exe ..\source-pdfs        # -> ..\source-pdfs-md
```

Output goes to the sibling `-md` / `-docx` / `-pdf` folder unless you choose one.

## Install

1. Download `docx2md.exe` from the [releases page](../../releases) and run it —
   no installer, no Python, no Go.
2. Install [pandoc](https://pandoc.org/installing.html) 3.x for Word and
   Markdown conversions. docx2md looks for it on `PATH`, then at
   `%LOCALAPPDATA%\Pandoc\pandoc.exe`, then wherever `PANDOC` points. PDF →
   Markdown works without pandoc.
3. Markdown → PDF needs either a pandoc PDF engine (for example
   [Typst](https://github.com/typst/typst) or a LaTeX distribution) or Microsoft
   Edge / Google Chrome for headless printing. It looks on `PATH`, then in the
   standard Windows/macOS install locations, or wherever `CHROME` points.

## Build from source

Needs [Lisette](https://lisette.run) (`lis`), Go 1.27+ and pandoc. The UI is
[MyGo](https://mygo.run), so the app is pure Go with no cgo:

```sh
lis test        # conversion tests, compared against the Python originals
release.cmd     # -> docx2md.exe with icon, version info and DPI manifest
build.cmd       # quick build with a console attached, for working on it
```

The tests convert the sample documents in `..\documents` and compare the output
byte for byte with `..\documents-md`, the Markdown the original Python tools
produced. They also check that the generated `.docx` really carries `m:oMath`
equations and embedded drawings, and cover PDF → Markdown and Markdown → PDF
with fixtures in `src\testdata` (skipping the PDF print test when no pandoc PDF
engine or browser is available).

## Layout

```
src/pandoc.lis       Word <-> Markdown: pandoc calls, the Lua filter, media handling
src/pdf.lis          PDF -> Markdown (go-fast-pdf), Markdown -> PDF (pandoc + browser/engine)
src/main.lis         the window: state, view, dialogs, the conversion task
src/pandoc.test.lis  Word/Markdown engine tests against the Python reference output
src/pdf.test.lis     PDF engine tests against fixtures in src/testdata
src/main.test.lis    state tests: which files switch the direction
assets/              icon, lockup and social preview (see assets/README.md)
```

## Credits

- [pandoc](https://pandoc.org) reads and writes Word and Markdown, and feeds
  the PDF writer.
- [go-fast-pdf](https://github.com/go-fast-docs/go-fast-pdf) reads PDFs into
  structured Markdown.
- Headless Chrome or Edge prints Markdown-built HTML to PDF when no pandoc PDF
  engine is installed.
- [MyGo](https://mygo.run) draws the window.
- [Lisette](https://lisette.run) compiles the app.
- The mark is set in [JetBrains Mono](https://www.jetbrains.com/lp/mono/)
  ExtraBold and Bold, baked to outlines — SIL Open Font License 1.1.

## License

[MIT](LICENSE).
