<p align="center">
  <img src="images/app-icon.png" width="104" alt="">
</p>

<h1 align="center">Torus · LaTeX for Mac and iPad</h1>

<p align="center">
  Write LaTeX, preview equations and build a PDF on your device.<br>
  Torus includes <strong>Trefoil</strong>, a typesetting engine written in Rust.
</p>

<p align="center">
  <a href="https://github.com/ChristosBouronikos/Torus-Downloads/releases/tag/v1.0"><strong>Get Torus 1.0</strong></a> ·
  <a href="#try-an-equation">Try an equation</a> ·
  <a href="https://github.com/ChristosBouronikos/Torus-Downloads/issues">Report a problem</a>
</p>

![Torus on Mac showing lecture notes, a section outline, a preview of a limit and the typeset PDF](images/torus-mac.webp)

## Download Torus 1.0

| Download | Requirements |
| --- | --- |
| [Mac · Apple silicon](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-macOS-arm64.zip) | macOS 26 or later on an M-series Mac |
| [iPad Simulator · Apple silicon](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-iPad-Simulator-arm64.zip) | Xcode on an Apple silicon Mac with an iPadOS 26 or later simulator runtime |

**Mac** · Unzip the download, move Torus to Applications and open it. This build is ad hoc signed and lacks Apple notarization. Gatekeeper may block the first launch.

**iPad Simulator** · Open an iPad in Xcode’s Simulator and drag the unzipped app onto it. This package runs only in Simulator. Physical iPads require a separately signed device build.

[SHA-256 checksums](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/SHA256SUMS.txt) · [Release notes and verification](https://github.com/ChristosBouronikos/Torus-Downloads/releases/tag/v1.0)

## From a first draft to a paper

- **Write offline.** Open a `.tex` file or start with a template for an article, thesis, presentation or set of lecture notes. The bundled engine, fonts and packages work without a TeX installation or an account.
- **Edit mathematics.** Search for a symbol, fill in a matrix or compose an integral. Torus inserts ordinary LaTeX that you can edit directly.
- **Find your place.** Use the outline to jump between sections. Move between a passage in the PDF and its source with SyncTeX.
- **Manage a project.** Choose a main file, search across chapters and insert citation keys from a BibTeX bibliography. Save a named checkpoint before a large revision.
- **Check the output.** Preview TikZ diagrams, inspect compiler messages and return to the line that needs attention. Mac users can also select an installed TeX distribution for projects that need additional packages.

![Torus on iPad showing the Insert Math palette and the LaTeX for a surface flux integral](images/torus-ipad.webp)

## Try an equation

Create a new document, replace its contents with the example below and choose **Compile**. The PDF should contain one displayed equation. Put the cursor inside the expression to see its preview beside the source.

```latex
\documentclass{article}
\usepackage{amsmath}
\begin{document}
\[
  \int_0^1 x^2\,\mathrm{d}x = \frac{1}{3}
\]
\end{document}
```

<img src="images/equation.png" width="620" alt="The integral of x squared from zero to one rendered above its LaTeX source">

## Support

For a compilation problem, include the app version, platform, first error and a small example that reproduces it. Remove personal details before posting to the public [issue tracker](https://github.com/ChristosBouronikos/Torus-Downloads/issues).

Torus and Trefoil are proprietary software by [Christos Bouronikos](https://cbouronikos.com/). This repository hosts downloads and screenshots. Third-party notices are included in each app.
