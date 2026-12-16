![Torus · A native LaTeX editor for Mac and iPad](images/torus.png)

# Write LaTeX and preview PDFs offline

<img align="left" src="images/app-icon.png" width="72" alt="">

**Torus is a native LaTeX editor for Mac and iPad.** Edit equations, cite papers and jump from a line in the PDF to its LaTeX source. The built-in compiler, **[Trefoil](#trefoil)**, is a LaTeX engine written in Rust. It runs offline with the fonts and packages that ship with Torus.

<p align="center">
  <a href="#download-torus-10"><strong>Download Torus 1.0</strong></a> &nbsp; · &nbsp;
  <a href="#trefoil">Engine benchmarks</a> &nbsp; · &nbsp;
  <a href="#try-an-equation">Try an equation</a> &nbsp; · &nbsp;
  <a href="https://github.com/ChristosBouronikos/Torus-Downloads/issues">Report a problem</a>
</p>

![Torus on Mac showing lecture notes, a section outline, a preview of a limit and the typeset PDF](images/torus-mac.webp)

## Download Torus 1.0

Both Release builds use Trefoil by default. The iPad download runs in Xcode’s Simulator on a Mac.

| Download | Requirements |
| --- | --- |
| [**Mac · Apple silicon** ↓ ZIP](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-macOS-arm64.zip) | macOS 26 or later on an M-series Mac |
| [**iPad Simulator** ↓ ZIP](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/Torus-1.0-iPad-Simulator-arm64.zip) | Xcode on an Apple silicon Mac with an iPadOS 26 or later simulator runtime |

**Mac** · Unzip the download, move Torus to Applications and open it. This build is ad hoc signed and lacks Apple notarization. Gatekeeper may block the first launch.

**iPad Simulator** · Open an iPad in Xcode’s Simulator and drag the unzipped app onto it. Physical iPads require a separately signed device build.

[SHA-256 checksums](https://github.com/ChristosBouronikos/Torus-Downloads/releases/download/v1.0/SHA256SUMS.txt) · [Release notes and verification](https://github.com/ChristosBouronikos/Torus-Downloads/releases/tag/v1.0)

## Writing a paper in Torus

**Start with a chapter or a single equation.** Open a `.tex` file or choose a template for an article, thesis, presentation or lecture notes. You can compile the first draft without an account or a separate TeX installation.

| While you write | In Torus |
| :--- | :--- |
| **Set an equation** | Search for symbols, fill in a matrix or compose an integral. Each tool inserts editable LaTeX. |
| **Check a proof** | Jump between sections in the outline. Use SyncTeX to find the source line behind a passage in the PDF. |
| **Revise a chapter** | Choose a main file, search the project, insert BibTeX citations and save a named checkpoint. |
| **Prepare the PDF** | Preview TikZ figures and follow compiler messages back to the line that needs attention. |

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

## Trefoil

![Trefoil · A TeX and LaTeX engine written in Rust](images/trefoil.png)

Torus 1.0 uses Trefoil in XeLaTeX mode by default. For a project that needs pdfLaTeX mode, put `% !TEX program = pdflatex` at the top of the main file. On Mac, you can also select an installed TeX distribution for packages outside the bundled collection.

Trefoil compiled a **10-page article in 182.1 ms**, the fastest time among the five engines tested. It took **77% less time than XeLaTeX** and used **38% less peak memory than Tectonic** on that article (148.4 MB versus 239.6 MB).

![Median time for a 10-page article in milliseconds. Trefoil 182.1, Tectonic 254.9, XeLaTeX 791.4, pdfLaTeX 871.3, LuaHBLaTeX 1,067.1.](images/article.png)

| Speed | PDF structure and text | Visual comparison |
| :--- | :--- | :--- |
| **4 of 5** documents compiled faster with Trefoil than with XeLaTeX | **5 of 5** matched XeLaTeX in structure and extracted text | **15 of 15** sampled pages matched XeLaTeX pixel for pixel at 100 dpi |

These results come from a **22 November 2026** command-line benchmark on an Apple M2. They measure the engine separately from the Torus interface.

<details>
<summary><strong>Compare all five documents and see how we measured them</strong></summary>

Median elapsed time in milliseconds. **Bold** marks the shortest time for each document.

| Document | Trefoil | XeLaTeX | pdfLaTeX | LuaHBLaTeX | Tectonic |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Article · 10 pages | **182.1** | 791.4 | 871.3 | 1,067.1 | 254.9 |
| 14 OpenType fonts · 13 pages | **1,028.2** | 1,327.3 | — | 2,541.8 | — |
| Images · 32 pages | 2,395.3 | 63,790.5 | **2,105.8** | 2,755.8 | 62,354.6 |
| TikZ · 3 pages | 1,111.8 | 1,545.7 | 1,702.3 | 1,931.1 | **940.7** |
| Long document · 108 pages | 1,321.9 | 1,182.0 | 1,137.0 | 2,524.7 | **625.4** |

**Method.** Trefoil revision `d5e649d51`, Release build, 8-core Apple M2, 16 GB RAM, macOS 27.2.1. Each median covers 3–9 runs under low system load, with six runs per engine for the article. Each run started a fresh process with a warm OS file cache and no auxiliary files. The times include startup, two passes, PDF output and SyncTeX. We compared three rendered pages per document.

**What affected the results.** XeLaTeX times include PDF conversion with `xdvipdfmx`, which alone took 63.17 seconds on the image test. The font test requires `fontspec`, so we skipped pdfLaTeX. Tectonic lacked that package in its offline cache. Each engine used its own packages and compression defaults. Output varied across engines, and Trefoil produced larger PDFs than XeLaTeX on all five inputs.

</details>

## Support

For a compilation problem, include the app version, platform, first error and a small example that reproduces it. Remove personal details before posting to the public [issue tracker](https://github.com/ChristosBouronikos/Torus-Downloads/issues).

Torus and Trefoil are proprietary software by [Christos Bouronikos](https://cbouronikos.com/). This repository hosts downloads and screenshots. Third-party notices are included in each app.
