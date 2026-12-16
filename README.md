![Torus, a turquoise and violet wireframe torus on midnight blue](images/torus.png)

# Torus · A native LaTeX editor for Mac and iPad

<img align="left" src="images/app-icon.png" width="68" alt="">

Write a proof, check the equation beside your cursor and jump from the finished PDF back to the line that produced it. Torus compiles locally with [Trefoil](#trefoil), so you can work offline without an account or a separate TeX installation.

<p align="center">
  <a href="https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-macOS-arm64.zip"><strong>↓ Download for Mac</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-iPad-Simulator-arm64.zip"><strong>↓ iPad Simulator</strong></a> &nbsp; · &nbsp;
  <a href="#download-torus-10">Installation</a> &nbsp; · &nbsp;
  <a href="https://cbouronikos.com/posts/writing-with-torus.html">Why I built it</a>
</p>

![Lecture notes on Mac with the section outline, a preview of a limit beside its source and the finished PDF](images/torus-mac.webp)

## Download Torus 1.0

Both downloads run on **Apple silicon Macs**. The iPad build runs in Xcode’s Simulator only.

| Download | Requirements |
| --- | --- |
| [**Mac · Apple silicon** ↓ ZIP](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-macOS-arm64.zip) | macOS 26 or later on an M-series Mac |
| [**iPad Simulator** ↓ ZIP](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-iPad-Simulator-arm64.zip) | Xcode on an Apple silicon Mac with an iPadOS 26 or later simulator runtime |

**On Mac**, unzip the download, move Torus to Applications and open it. This build is ad hoc signed and lacks Apple notarization. Gatekeeper may block the first launch.

**In iPad Simulator**, open an iPad in Xcode’s Simulator and drag the unzipped app onto it. Physical iPads require a separately signed device build.

[SHA-256 checksums](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/SHA256SUMS.txt) · [Release notes and verification](https://github.com/ChristosBouronikos/Torus-Downloads/releases/tag/v1.0)

## Write the mathematics

Put the cursor inside an expression to see it typeset. On Mac, open **Equation Canvas** to scan the equations in a chapter together. On iPad, fill in the bounds of an integral or the entries of a matrix. Torus inserts ordinary LaTeX that you can edit by hand.

| Mac · Equation Canvas | iPad · Integral composer |
| :--- | :--- |
| [![Thesis source, PDF and a list of typeset expressions in Equation Canvas](images/torus-canvas.webp)](images/torus-canvas.webp) | [![Definite integral preview above editable fields for its bounds, expression and variable](images/torus-integral.webp)](images/torus-integral.webp) |

<details>
<summary><strong>See how to write a surface integral on iPad</strong></summary>

Choose **Surface flux** in Insert Math. Enter the surface, vector field and unit normal, then check the preview before inserting the expression.

![The surface flux composer shows the integral, its three fields and the LaTeX it will insert](images/torus-ipad.webp)

</details>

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

## Work across a whole paper

Start from one of **38 templates** or open an existing folder and select the main file. The outline follows the structure of the document as you write.

| Mac · Academic CV | iPad · Source and PDF |
| :--- | :--- |
| [![An academic CV in the light Parchment theme with an outline and PDF preview](images/torus-cv.webp)](images/torus-cv.webp) | [![LaTeX source and its typeset page sharing the iPad screen in landscape](images/torus-split.webp)](images/torus-split.webp) |

- **Find a reference.** Look up BibTeX citation keys, spot duplicates and rename a label across the project.
- **Check a figure.** Preview TikZ drawings, turn data into PGFPlots charts and arrange several panels in a figure.
- **Follow a correction.** Use SyncTeX to jump from the PDF to the source. Select a compiler diagnostic to open the line with an explanation.
- **Navigate with VoiceOver.** Use the rotor to move by heading, equation, figure, table or bookmark.
- **Review a revision.** Save a checkpoint, compare PDF builds and export the project as a ZIP. On Mac, review Git changes and commit from the editor.

[Explore the editor and more screenshots](https://cbouronikos.com/torus/#tools)

## Trefoil

[**Trefoil**](https://github.com/ChristosBouronikos/Trefoil-Downloads) is the Rust LaTeX engine built into Torus. It runs in XeLaTeX mode by default. To request pdfLaTeX mode, put `% !TEX program = pdflatex` at the top of the main file. On Mac, you can select an installed TeX Live distribution for projects that need additional packages or external programs.

[Compile a TikZ knot](https://github.com/ChristosBouronikos/Trefoil-Downloads#a-knot-in-one-page) · [Compare five LaTeX engines](https://github.com/ChristosBouronikos/Trefoil-Downloads#benchmarks)

## Support

For a compilation problem, include the app version, platform, first error and a small example that reproduces it. Remove personal details before posting to the public [issue tracker](https://github.com/ChristosBouronikos/Torus-Downloads/issues).

Torus and Trefoil are proprietary software by [Christos Bouronikos](https://cbouronikos.com/). This repository hosts downloads and screenshots. Third-party notices are included in each app.
